---
title: Contracts You Can Prove
tags: [contracts, ai, software-design]
summary: An introduction to formal verification with contracts and the nex verify command.
---

Here is a function that finds the point halfway between two positions. It is the kind of small helper a model writes in a second, in the middle of a large PR, that nobody looks at closely:

```nex
function middle(low, high: Integer): Integer
require
  ordered: 0 <= low and low <= high
do
  result := (low + high) / 2
ensure
  between: low <= result and result <= high
end
```

The contract says what callers may pass (`require`) and what they get back (`ensure`). The code looks right, and the obvious tests agree: `middle(2, 9)` is 5, and `middle(0, 0)` is 0. [`nex check`](nex-check.html), which makes up its own tests from the contract, tried it 3,000 times for me and reported no failures.

Still, it has a bug, and [`nex verify`](../docs/cmd/verify.html) finds it:

```text
$ nex verify middle.nex
middle.nex: 0 calls with preconditions
  proved   0

middle.nex: 1 routine, 3 obligations
  proved   2
  failed   1

  middle, line 1
    line 5    FAILED  `low + high` fits in an Integer
              middle(9223372036854775807, 9223372036854775807) breaks it
```

When `low` and `high` are both very large, their sum is too big for an `Integer`, and the program stops with an arithmetic overflow. The answer would have fitted. The step on the way to it doesn't.

This is a famous bug. Java's own binary search computed its middle this way, and it lay there [for about nine years](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/) before a program ran into it. The people who wrote and reviewed that code were some of the brightest in this field. Tests didn't help either, because people often don't think of trying numbers that large.

## Reasoning instead of trying

How did `nex verify` find a call that 3,000 random ones missed? Not by trying more of them. There are far too many pairs of `Integer`s for that: at a billion a second, it would take far longer than the universe has existed.

It reasons about the code instead. You already know how to do this. If someone claims that `n + n` is even for every whole number `n`, you don't start with 1 and work your way up. You notice that `n + n` is twice something, and you are done, for all of them at once.

`nex verify` does the same with a routine and its contract. It turns them into a question of logic: *is there any input that the precondition allows, for which something goes wrong?* A program called a solver, here [Z3](https://github.com/Z3Prover/z3), looks for the answer. If there is such an input, you get to see it. If the solver can show there is none, the routine is **proved**, and no test could ever break it.

This is called *formal verification*. It has a reputation for being difficult, and for being reserved for avionics and cryptography. Doing it for a whole system is difficult. But `nex verify` puts it within reach of any programmer who can write a contract for a function or a class: asking the question is a single command.

The report produced by `nex verify` counts *obligations*. Each is something that must be true for the routine to work. `middle` has three: the sum must fit in an `Integer`, the division must be safe, and the postcondition must hold. Two are proved and one fails.

The fix is to add half the distance to `low`, so that no step is larger than the answer:

```nex
  result := low + (high - low) / 2
```

```text
$ nex verify middle.nex
middle.nex: 0 calls with preconditions
  proved   0

middle.nex: 1 routine, 4 obligations
  proved   4
```

There are now four obligations, because there is one more step, and all of them are proved. That is a different kind of statement from "all tests pass". It covers every pair of numbers the precondition allows, including the ones nobody will ever think of.

## An old friend

Two earlier posts used a small bank account as an example:

```nex
class Account
  note "A bank account that never goes overdrawn."
feature
  balance: Integer

  deposit(amount: Integer)
    note "Add `amount` to the balance."
  require
    positive: amount > 0
  do
    balance := balance + amount
  ensure
    increased: balance = old balance + amount
  end

  withdraw(amount: Integer)
    note "Take `amount` out of the account."
  require
    positive: amount > 0
    enough: amount <= balance
  do
    balance := balance - amount
  ensure
    decreased: balance = old balance - amount
  end

invariant
  never_overdrawn: balance >= 0
end
```

`nex check` finds nothing wrong with it. I ran it again for this post: 3,000 calls, no failures. Here is `nex verify`:

```text
$ nex verify account.nex
account.nex: 0 calls with preconditions
  proved   0

account.nex: 2 routines, 8 obligations
  proved   7
  unknown  1

  deposit (Account), line 6
    line 11   `balance + amount` fits in an Integer
              Z3 finds it fails when amount is 1, balance is 9223372036854775807
```

Seven of the eight are proved. Among them is the one the class exists for: neither method can leave the account overdrawn. The eighth is another overflow, which I had missed in both posts. Nothing stops a deposit that takes the balance past the largest `Integer`.

It is reported as *unknown* and not *failed* because `nex verify` calls something failed only after running the code and seeing it break. So far it can do that for functions, but not for methods. Read "Z3 finds it fails when" as a strong hint, and look at the values. If they could happen, it's a bug.

You may decide that no account will ever hold nine quintillion. That's a fair decision and as a decision, it should be written down, as a line to the precondition of `deposit`. Now we get all eight as proved:

```nex
  require
    positive: amount > 0
    room: amount <= 9223372036854775807 - balance
```

### Catching the agent

In [*When Code Is Cheap*](when-code-is-cheap.html), an agent was asked to charge a fee of 1 for every withdrawal. Its change broke the postcondition, so it loosened the postcondition until the program ran:

```nex
  do
    balance := balance - amount - 1   -- new: a flat fee
  ensure
    decreased: balance < old balance
  end
```

`nex verify` isn't fooled. The new report has one more entry:

```text
  withdraw (Account), line 16
    line 28   invariant never_overdrawn: balance >= 0, where it ends
              Z3 finds it fails when amount is 1, balance is 1
```

Take 1 from an account that holds 1, pay the fee, and the balance is -1. The weaker postcondition is proved. The invariant isn't, because it is no longer true.

## When it says "unknown"

The answer "unkown" is the one you will meet most when you start, so here is a typical case. This function returns the position of the largest number in an array:

```nex
function index_of_largest(items: Array[Integer]): Integer
require
  not_empty: items.length > 0
do
  from
    let i := 1
  until
    i = items.length
  do
    if items.get(i) > items.get(result) then
      result := i
    end
    i := i + 1
  end
ensure
  in_range: 0 <= result and result < items.length
  largest: across items as x all x <= items.get(result) end
end
```

The code is correct, but the report proves only two of the six obligations, and says this about the last one:

```text
    line 17   largest: across items as x all x <= items.get(result) end
              it depends on `result` after some passes of the loop at line 5,
              which has no invariant: add one that says what each pass keeps true
```

A loop may run any number of times, and the solver can't follow it round and round for ever. It needs to know what stays true from one pass to the next. That's called a *loop invariant*, and you already have one in your head when you write a loop. Here it is: *`result` is the position of the largest number seen so far*. In Nex you write it down, next to a `variant`, a number that gets smaller on each pass and so shows that the loop ends:

```nex
  from
    let i := 1
  invariant
    position: 1 <= i and i <= items.length
    candidate: 0 <= result and result < i
    so_far: across 0 |..| i - 1 as k all items.get(k) <= items.get(result) end
  variant
    items.length - i
  until
    i = items.length
  do
```

The line `so_far` reads: for every position `k` from 0 to `i - 1`, the number there is at most the one at `result`. With that, there are 21 obligations, and all of them are proved. The function is right for every array that isn't empty, of any length.

So *unknown* doesn't mean *wrong*. It means "you know something about this code that you haven't told me yet", or sometimes "this uses something I can't follow yet". The contract is still checked whenever the program runs, as it always was.

## One contract, three uses

This is what I like most about it: nothing new had to be written for `middle` or `Account`. The contracts were already there.

| | What it tells you | What it costs |
|---|---|---|
| **Run the program** | whether *this* call kept its promise | nothing more to write |
| **`nex check`** | whether thousands of made-up calls kept theirs | one command |
| **`nex verify`** | whether *any* call can break one | one command, and an invariant for each loop |

They catch different things. `nex check` runs the real code, so it can handle almost anything you write, but it only sees the calls it makes. `nex verify` sees every call, but only of code it can follow. Start with `nex check`, and use `nex verify` on the parts where a mistake would really hurt.

## Why now

Formal verification is decades old. Languages such as [Dafny](https://dafny.org) and [SPARK](https://github.com/AdaCore/spark2014) are built around it, and tools such as [OpenJML](https://www.openjml.org) and [KeY](https://www.key-project.org) bring it to Java. Most programmers have never used any of them, and for a good reason: writing the code was already expensive, and proving it cost more.

Models have changed both sides of that. They write code faster than anyone can review it, so the need for a check that doesn't get tired has grown. They are also willing to do the tedious part. An invariant is hard to guess and easy to check, which makes it a good job for a model: if it guesses wrong, the proof simply fails, and nothing false gets through.

That leads us to the following way of working:

1. **We write the contract**, or read it closely if a model drafted it. This is the part that says what we want.
2. **The model writes the body**, and the loop invariants.
3. **It runs `nex verify --strict`** and reads the report. The report names the line, the clause and often the values that break it, which is much more to go on than "it doesn't work". With `--strict`, the command exits with status 1 until everything is proved, so an agent or a CI job knows when to stop.
4. **We review the changes to the contract**, not every line of the code.

The last step is the one we can't skip. An agent can always get a clean report by promising less. If the one in the fee example had also changed `withdraw` to require `amount + 1 <= balance`, `nex verify` would have proved the method without complaint. The class would keep its promises, but they would be different promises. A proof says that the code matches the contract. Only we can say that the contract matches what we meant.

## Limits

`nex verify` is experimental, and there is a lot it doesn't do yet.

- It doesn't follow everything in the language: routines with a `rescue`, for example, or what a function held in a variable returns. When it meets something it can't follow, it says so and doesn't guess. Please see the [command reference](../docs/cmd/verify.html#what-is-not-verified) for more details.
- It proves things about your code, not about the world around it: files, the network, or a Java library you call.
- It assumes that contracts are checked when the program runs. Under `--skip-contracts`, a proof tells you less.
- A proof is only as good as the contract. A function that promises nothing is very easy to prove.

## Try it

You need Nex 0.8.5 or later. The first run downloads Z3 (40 MB, once), and after that each example here took between six and ten seconds on my machine. Save `middle` from the top of this post as `middle.nex`, and run:

```sh
$ nex verify middle.nex
```

Then pick a small function of your own that calculates something, give it a `require` and an `ensure`, and see what comes back.

The [command reference](../docs/cmd/verify.html#try-it) has more small programs to try, and [Chapter 25 of Programming with Nex](../docs/programming-with-nex/chapter_25.html#proving-the-contracts) introduces proofs next to testing.
