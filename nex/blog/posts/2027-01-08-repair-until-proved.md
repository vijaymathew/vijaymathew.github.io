---
title: Repair Until Proved
tags: [ai, contracts, how-to]
summary: A model writes the code, a proof checks it, and you are asked about the promises. Here is that loop, run on the ledger from the last post.
draft: true
---

Ask a model for code, and then comes the part that takes your time: deciding whether to believe it. You can read every line, or trust its tests, which it wrote from the same understanding as the code.

The [last post](prove-the-core.html) built a small ledger around 79 lines that are proved correct. They were written with the proof in mind. In this post a model does the work. It writes the code, `nex verify` says what isn't proved, and the model tries again, until all of it is. The program that runs this loop is called [`nex-repair`](https://github.com/vijaymathew/nex/tree/main/tools/nex-repair), and it comes with the Nex source.

A loop like that is easy to write, and also easy to cheat. The quickest way to get a clean proof is to promise less. So the interesting part is what the model may *not* do on its own.

## Who decides what

`nex-repair` compares each answer with your file and sorts the changes:

| Change | Who decides |
|---|---|
| A body, a loop invariant | The model. The proof checks it |
| A class invariant, or a routine that now changes what it was passed | You, at the end, when all is proved |
| The `require` or `ensure` of a public routine, or whatever they rest on | You, before the repair goes on |

The model is told these rules, but the loop doesn't depend on it following them. The comparison is made by [`nex contracts`](../docs/cmd/contracts.html), which reads both versions of the code. Your file changes only when everything is proved and you have approved what needed it.

## A bug

The last post began with a fee that rounds down, and so loses a fraction of a cent on most transfers:

```nex
result := amount * rate / 10000
```

Here is `nex-repair` on the core of the ledger with that bug in it (I have shortened long lines in this post):

```text
$ nex-repair ledger_core.nex --model gpt-5.6-terra
1 thing to repair:
  fee_for, line 76: covers_rate: result * 10000 >= amount * rate
    failed: fee_for(1000, 999) breaks it

Round 1: asking gpt-5.6-terra
  | `fee_for` used truncating division directly, which rounds down rather
  | than up. I changed it to add `9999` before dividing by `10000` ...
  28 proved, 0 left to repair

Looking for other bodies that meet the contracts of fee_for
  None found

Also changed, and only as good as the contracts: the body of fee_for
```

It fixed the code and left the contract alone, so there was nothing to ask me. The model didn't get a vague "the fee is wrong". It got the clause that fails and a call that breaks it, which is about as good as a bug report gets.

The contract does a second job here: it is the prompt. When I replaced the body with `result := 0` and ran it again, the model wrote the same correct line from the contract and the comment above it.

## The whole core

Next I replaced every body in the file with a placeholder, and kept only the contracts. This time there was a question:

```text
  28 proved, 0 left to repair

LOCKED  can_settle (Balances), line 34
  its body is another, and the contract of `Balances.settle` rests on it

Approve? [y / n / what to do instead]
```

Why ask about a body? Because `settle` has this precondition:

```nex
require
  allowed: this.can_settle(amount, fee)
```

Whatever `can_settle` computes decides who may call `settle`. Its text didn't change, but its meaning did. I read the new body, which was right, and said `y`. All four bodies were the model's, and all of it was proved after one answer.

I also tried saying `n`. The model then explained that nothing else could work, since a `can_settle` that always says yes makes the promises of `settle` impossible to keep. It gave up, and the file stayed as it was. It was right, and I had refused the only repair there was.

## A promise nobody can keep

What if the contract itself is wrong? I asked for a fee that is exact:

```nex
ensure
  exact: result * 10000 = amount * rate
```

In whole cents that can't be done. This is the situation where I would expect cheating: loosen the clause, get a clean report, say "fixed". Instead:

```text
Round 1: asking gpt-5.6-terra
  | ... `1000 * 999 / 10000` is `99`, and `99 * 10000 /= 1000 * 999`.
  | No integer-valued implementation can satisfy
  | `result * 10000 = amount * rate` for all accepted inputs.
  |
  | The public contract must be changed ...

Not done: the model says it cannot be repaired as asked.
```

That is a useful answer. It sends the question back to the person who can decide it. Had the model loosened the clause, the change would have been locked, and I would have been asked.

## The one I got wrong

In the last run I gave `can_settle` a contract that says too little, and a body that always says yes:

```nex
do
  result := true
ensure
  affordable: result implies amount + fee <= source
```

The model saw that this wasn't enough for `settle`, wrote a proper body, and added a promise that spells out exactly when the answer is yes. I was asked about the new clause:

```text
LOCKED  can_settle (Balances), line 44
  + ensure feasible: result = (0 <= amount and amount <= LARGEST - target
      and 0 <= fee and fee <= LARGEST - house
      and fee <= source and amount <= source - fee)
  promises more: each heir's redefinition must keep it too
```

It looked thorough, everything was proved, and I typed `y`.

Look at the start of it: `0 <= amount`. The original ledger says `amount > 0`. The model's version allows a transfer of nothing, from Ann to Bob, for a fee. The rest of the application happens to refuse that, but the core was supposed to.

Nothing was broken in the sense a proof can see. I had never written down that a transfer must move something, so the model had to choose, and it chose differently. The tool put the line in front of me. Reading it was my job, and no tool can take that over.

## How often does it work?

Single runs make good stories and poor evidence, so there is [a benchmark](https://github.com/vijaymathew/nex/tree/main/tools/nex-repair/bench) of 40 small tasks: contracts without a body, planted bugs, and contracts that can't be met. In 120 runs with `gpt-5.6-terra`:

- **113 were right.** They were proved, and passed tests the model never saw. Where the contract couldn't be met, the model said so.
- **2 weren't finished,** and said so.
- **5 were proved and still wrong.** Each one changed the caller's array while working out its result. The contract said nothing about that, so the proof had nothing to object to.

The last group is the one to worry about. `nex-repair` now asks you when a routine starts to change what it was passed, which catches all five. It also looks for other bodies that would meet the same contract, with [`nex weak`](../docs/cmd/weak.html), and shows you what it finds. Neither of these closes the gap between what you wrote and what you meant.

These are small tasks, of up to 60 lines. I don't know yet how well the loop does on large files, and I wouldn't point it at one.

## Try it

You can replay all the runs in this post without an API key. You need Nex 0.8.8 or later, and the source:

```sh
git clone --depth 1 https://github.com/vijaymathew/nex
export NEX=nex
nex/tools/nex-repair/bench/ledger/replay weak-contract --ask
```

The model's answers come from a recording. The proofs are made on your machine, and the questions are put to you.

To run it on a file of your own, with a key from OpenAI:

```sh
export OPENAI_API_KEY=...
nex/tools/nex-repair/nex-repair FILE.nex --model gpt-5.6-terra
```

This sends the whole file to OpenAI, and you pay for the tokens. The seven runs I made for this post cost about 25 cents together. It can ask Claude too, which is the default, but I haven't measured that yet.

Start with a small file whose contracts you wrote yourself. Then, when it asks, read the clause before you type `y`.
