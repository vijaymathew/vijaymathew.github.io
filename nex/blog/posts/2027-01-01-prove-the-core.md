---
title: Prove the Core, Test the Rest
tags: [contracts, how-to, software-design]
summary: How to prove the critical part of a REST API, and what the proof doesn't cover.
---

Here is a line of code that works out the fee for a transfer:

```nex
result := amount * rate / 10000
```

The calculation looks straightforward and simple. The only problem is that it loses money. `amount` is in cents and `rate` in hundredths of a percent, so at a rate of 50 (half a percent), sending 2501 cents costs 12. Half a percent of 2501 is 12.505. The division rounded down, and whoever runs the service is about half a cent short, on that transfer and on most others.

A test finds this only if somebody thinks of the right numbers. A proof covers all of them. But proving a whole application, with its web server and its database, is more than most teams can take on.

The good news is that you don't have to prove the whole service. In most applications only a small part is concerned with critical aspects like monetary calculations or data security, and the rest carries data to and from it. This post shows how to build a small ledger service that way: a REST API and a SQLite database around 79 lines that are proved to keep their contracts. It uses [Nex](https://schemer.in/nex.html), a language with contracts built in, and VS Code. You don't need to have used formal verification before; [Contracts You Can Prove](contracts-you-can-prove.html) is a gentler introduction to it.

## Setting up

You need Java 17 or later. To install Nex on Linux or macOS, use these commands:

```sh
curl -fsSL -o bootstrap-install.sh https://raw.githubusercontent.com/vijaymathew/nex/main/bootstrap-install.sh
bash bootstrap-install.sh jvm --prefix "$HOME/.local"
```

Make sure `~/.local/bin` is on your `PATH`. On Windows, see the [installation guide](https://github.com/vijaymathew/nex/blob/main/INSTALL.md). Then get the example and the VS Code extension:

```sh
git clone --depth 1 --branch v0.8.8 https://github.com/vijaymathew/nex
curl -fLO https://github.com/vijaymathew/nex/releases/download/v0.8.8/nex-0.8.8.vsix
code --install-extension nex-0.8.8.vsix
code nex
```

Note that the Z3 SMT solver also gets installed with this, as Nex needs it to find proofs.

## The core

The complete source of the service we are building is in [`examples/ledger`](https://github.com/vijaymathew/nex/tree/main/examples/ledger). We will discuss only the relevant parts here.

The kernel of the service that must not be wrong is in `ledger_core.nex`. This is the fee calculation:

```nex
function fee_for(amount, rate: Integer): Integer
require
  amount_in_range: 0 <= amount and amount <= Balances.LARGEST
  rate_in_range: 0 <= rate and rate <= 10000
do
  result := (amount * rate + 9999) / 10000
ensure
  covers_rate: result * 10000 >= amount * rate
  under_a_cent_over: result * 10000 < amount * rate + 10000
  at_most_amount: result <= amount
end
```

`require` is what the caller must see to. `ensure` is what the function promises in return: the fee covers the rate, by less than a cent too much, and is never more than the amount sent. Together they are the function's *contract*. It says what a correct fee is, and nothing about how to work it out.

The other half is a class, `Balances`, with the three balances a transfer touches: the payer's, the receiver's, and that of the house, which keeps the fees. Its `settle` does the transfer:

```nex
settle(amount, fee: Integer): Balances
require
  allowed: this.can_settle(amount, fee)
do
  result := create Balances.make(source - amount - fee, target + amount, house + fee)
ensure
  nothing_lost: result.source + result.target + result.house = source + target + house
  paid: result.source = source - amount - fee
  received: result.target = target + amount
end
```

`nothing_lost` is the rule everybody cares about: no cent disappears, and none is made. The class also has an *invariant*, which holds for every `Balances` there is:

```nex
invariant
  source_ok: 0 <= source and source <= LARGEST
  target_ok: 0 <= target and target <= LARGEST
  house_ok: 0 <= house and house <= LARGEST
```

So nobody is ever overdrawn. The upper limit is there so that no sum can overflow.

## Proving it

Open `examples/ledger/ledger_core.nex`, press Ctrl+Shift+P and run **Nex: Verify File**. A few seconds later there is a line above each routine: `✓ 11 proved` above `settle`, and `✓ 6 proved` above `fee_for`.

![VS Code after verifying ledger_core.nex: 6 proved above fee_for, and no problems](images/prove_the_core/screenshot_01.png)

That isn't a test run. Each of those is shown to hold for every amount, rate and balance the contracts allow.

Now put the bug from the top of this post into `fee_for`:

```nex
result := amount * rate / 10000
```

Save and verify again. The line above `fee_for` becomes `✗ 1 fails, 4 proved`, and the Problems panel says:

```text
Fails: covers_rate: result * 10000 >= amount * rate
fee_for(1000, 999) breaks it
```

![VS Code with the rounding bug in fee_for: 1 fails, 4 proved, and the Problems panel shows that fee_for(1000, 999) breaks covers_rate](images/prove_the_core/screenshot_02.png)

Nobody had to think of 1000 and 999. Z3 found them, and Nex then called the function with them to make sure that it really breaks its promise. At 9.99 percent, the fee for 1000 cents should be 99.9, and the function says 99.

## The tempting fix

There are two ways to make that message go away. One is to fix the rounding. The other is to change the promise, so that the wrong answer counts as right:

```nex
covers_rate: result * 10000 > amount * rate - 10000
```

Keep the bug, make this change, and verify. Everything is proved again. A person in a hurry might do this, and so might a coding assistant told to make the errors go away. The proof can't object: it compares the code with the contract, and now they agree.

So the contract is what needs a reviewer. Run **Nex: Show Contract Changes**, which compares the file with your last commit, and this appears at the clause:

```text
LOCKED promises less: callers may rely on what is gone
```

![VS Code marking the weakened covers_rate clause as LOCKED, with the old and new clause in the Problems panel](images/prove_the_core/screenshot_03.png)

`LOCKED` means that the change touches what callers rely on, so a person should decide. Changes inside a body aren't marked, since the proof looks after those. The same report is there on the command line, where it can run before a merge:

```text
$ cd nex/examples/ledger
$ git show HEAD:./ledger_core.nex > /tmp/ledger_core.nex
$ nex contracts /tmp/ledger_core.nex ledger_core.nex
ledger_core.nex: 1 change to decide

  LOCKED    fee_for, line 76
            - ensure covers_rate: result * 10000 >= amount * rate
            + ensure covers_rate: result * 10000 > amount * rate - 10000
            promises less: callers may rely on what is gone

  free: the body of fee_for
```

It exits with 1 when there is something to decide. Undo both changes before you go on.

This is also a good way to work with an AI assistant. It writes the code, the proof checks it, and you review what changed in the contracts, which is far less to read than all the code. A later post will show that as a loop, where a model repairs the code until it is proved and has to ask before it touches a promise.

## Is the contract any good?

A proof is only worth as much as the contract. `settle` may only be called when `can_settle` says so. Suppose `can_settle` made just this promise:

```nex
ensure
  affordable: result implies amount + fee <= source
```

It sounds right: if the answer is yes, the payer has the money. And everything is proved. But `nex weak` looks for other bodies that would keep the same promise, and it finds one (shortened here):

```text
$ nex weak ledger_core.nex
ledger_core.nex: 4 contracts tested, 1 met by a body that does something else

  Balances.can_settle, line 34
    its body can be left empty
      after let o1 := create Balances.make(1, 0, 0), o1.can_settle(1, 0)
      returns false, and yours returns true
```

With an empty body, `can_settle` always answers no. That is a bank that refuses every transfer, and it would have been proved correct. This is easy to miss: an earlier version of this very example had the same hole. The contract in the repository says exactly when the answer is yes, and `nex weak` finds nothing more to say about it. That doesn't prove the contract is right, but it is a good question to ask before you trust one.

## The rest of the application

Around the core are about 500 lines of ordinary code: SQL, JSON, HTTP routes, and a class that puts them together. None of it is proved. Old-school testing should suffice here. This is where it meets the core:

```nex
let before: Balances := create Balances.make(source_cents, target_cents, house_cents)
let fee: Integer := fee_for(amount, rate)
if before.can_settle(amount, fee) then
  let after: Balances := before.settle(amount, fee)
  store.set_balance(source, after.source)
  store.set_balance(target, after.target)
  store.set_balance("house", after.house)
```

This part has tests, in `checks.nex`. They need the SQLite driver. In `nex/examples/ledger`:

```sh
curl -o sqlite-jdbc.jar https://repo1.maven.org/maven2/org/xerial/sqlite-jdbc/3.55.0.0/sqlite-jdbc-3.55.0.0.jar
nex checks.nex --classpath sqlite-jdbc.jar
nex server.nex --classpath sqlite-jdbc.jar
```

With the server running, move some money from another terminal:

```text
$ curl localhost:8080/accounts -d '{"name": "ann", "balance": 10000}'
{"name":"ann","balance":10000}
$ curl localhost:8080/accounts -d '{"name": "bob", "balance": 0}'
{"name":"bob","balance":0}
$ curl localhost:8080/transfers -d '{"from": "ann", "to": "bob", "amount": 2501}'
{"amount":2501,"fee":13,"balance":7486}
$ curl localhost:8080/transfers -d '{"from": "ann", "to": "bob", "amount": 7487}'
{"error":"ann cannot pay 7487 and a fee of 38"}
```

## What the proof doesn't cover

The proof says: given these three balances, the new ones are right. It says nothing about where they came from or what happens to them next. Three things can still go wrong.

**Two transfers at once.** Ann has 10000. She pays Bob and Carl 2501 each, at the same moment, and both transfers read her balance before either saves:

```nex
intern Ledger_Core

let fee: Integer := fee_for(2501, 50)

-- Both transfers read the balances before either has saved.
let first: Balances := create Balances.make(10000, 0, 0)
let second: Balances := create Balances.make(10000, 0, 0)

let to_bob: Balances := first.settle(2501, fee)
let to_carl: Balances := second.settle(2501, fee)

-- Both save. The second overwrites Ann's balance, and the house's.
print(to_carl.source + to_bob.target + to_carl.target + to_carl.house)
```

This prints 12501. The core is proved, both calls are correct, and there is more money than before. What prevents it is a database transaction around the reading and the saving, and `checks.nex` tests that: 400 transfers over HTTP from 8 customers at once, and then a count of the cents.

**A transfer from Ann to Ann.** The core gets two balances and can't know that they belong to one account. Without a check for it, Ann starts with 10000, sends herself 2500, and the ledger then holds 12513. The code around the core refuses such a transfer.

**A bad balance in the database.** Someone edits a row by hand, and Ann's balance is now over the limit. The proof assumed that would never happen. But Nex also checks contracts while the program runs, so the next transfer stops before any money moves:

```text
Error: Precondition violation: source_in_range
```

The same line that the proof relies on guards the door to the code that isn't proved. You write it once, and it does both jobs.

## Doing this in your own application

1. **Find the rules that must not be wrong.** Look for the code whose bugs would cost money or data. It is often arithmetic, limits or permissions, and it is often short.
2. **Move them out of reach of everything else.** No files, no clock, no database: values in, values out. This helps even if you never prove a line.
3. **Write down what correct means,** as contracts, and prove them.
4. **Ask if the contracts say enough,** and review every change to them.
5. **Test the rest,** above all where it hands values to the core.

But keep in mind that, like any powerful tool, `nex verify` has its limits. It is at its best with whole numbers, simple classes and arrays of plain values. It can't follow everything, and when it can't prove something it says so and doesn't guess. A core like this one suits it well. A whole application wouldn't.

That is fine, because the aim was never to prove everything. It was to know that when something goes wrong, you can look first at the code around the core, and at what the contracts say.

The whole example is in [`examples/ledger`](https://github.com/vijaymathew/nex/tree/main/examples/ledger), and the commands are described in the command reference: [`nex verify`](../docs/cmd/verify.html), [`nex weak`](../docs/cmd/weak.html), [`nex contracts`](../docs/cmd/contracts.html) and [the editor support](../docs/cmd/other.html#proofs-in-the-editor).
