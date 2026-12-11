---
title: Patterns for Services That Stay Up
tags: [software-design, concurrency, contracts]
summary: Reliability and scaling patterns for services, distilled from the Internet's core design principles.
---

The Internet is built from parts that fail all the time — links drop packets, routers reboot, and messages may arrive twice, late or never. It works anyway because of a few design decisions. In this blog post we look at how they apply to the high-level, distributed software components and services that we normally build as software engineers. A service architecture faces the same challenges as the Internet, but at a different scale. A call to another service can time out, fail, or succeed without the caller ever hearing about it. This post works through the patterns that carry over, using Nex tasks and channels to show them. It ends with the places where these patterns stop working, because services have problems a network doesn't.

## The model

In Nex, a thread of execution is known as a *task*. In this post we model a service as a task that receives requests from a channel. Each request carries its own reply channel, and the client waits on that channel for the answer. Here is a payment request:

```nex
class Payment
create
  make(id: String, amount: Integer, deadline: Integer, reply: Channel[String])
  do
    this.id := id
    this.amount := amount
    this.deadline := deadline
    this.reply := reply
  end
feature
  id: String
  amount: Integer
  deadline: Integer
  reply: Channel[String]
end
```

A channel inside one process never loses, duplicates or reorders a value, so a network's failures have to be put in on purpose. The server below loses 30% of its replies. It is the worst kind of failure for a client: the payment was made, but the client is never told.

```nex
intern time/Date_Time

function serve(queue: Channel[Payment], ledger: Ledger)
do
  from let open := true until not open do
    if ?queue.receive(1000) as p then
      if now() < p.deadline then
        let answer := ledger.apply(p)
        if random_real() > 0.3 then   -- lose 30% of the replies
          p.reply.send(answer, 10)
        end
      end
    else
      open := false
    end
  end
end

function now(): Integer
do
  result := create Date_Time.now().epoch_millis
end
```

The server stops after a second with no requests. The deadline check is explained [below](#backpressure-and-load-shedding).

## Correctness belongs at the endpoints

A client that hears nothing back can't tell a lost request from a lost reply. The only safe thing it can do is send the request again, and so the server must make a repeated request harmless. Infrastructure in the middle can't do this for you. A queue that promises "exactly-once delivery" still can't know whether your handler finished its work before it crashed. The check has to be made at the place that knows what "done" means.

TCP solves this with sequence numbers. The receiver uses them to spot a segment it has already seen, and drops it. In a service, an *idempotency key* does the same job: the client picks an id for the operation and sends it with every attempt. The ledger remembers which ids it has applied:

```nex
class Ledger
create
  make
  do
    applied := {}
  end
feature
  balance: Integer
  applied: Map[String, String]

  apply(p: Payment): String
  require
    positive: p.amount > 0
  do
    if not applied.contains_key(p.id) then
      balance := balance + p.amount
      applied.put(p.id, "accepted " + p.id)
    end
    result := applied.get(p.id)
  ensure
    applied_once: old applied.contains_key(p.id) implies balance = old balance
    remembered: applied.contains_key(p.id)
  end
end
```

The postcondition `applied_once` says what idempotent means for this class: a payment the ledger has already seen leaves the balance alone. The repeated request still gets the answer stored the first time, so a client that retries gets the same reply it would have got if nothing had been lost. Take out the `if` and apply the same payment twice, and the contract reports it on the second call:

```text
Error: Postcondition violation: applied_once
  Ledger.apply does not deliver its postcondition `applied_once`.
```

Idempotency also takes care of a subtler problem. A reply that arrives after the client gave up can be read by the client's *next* attempt. Since every attempt for an id gets the same answer, it doesn't matter which one the client reads.

## Timeouts, retries and backoff

The client waits a limited time for each reply, and tries again with the same id:

```nex
function pay(shards: Array[Channel[Payment]], id: String, amount: Integer, max_attempts: Integer): ?String
require
  some_attempts: max_attempts > 0
do
  let reply: Channel[String] := create Channel[String].with_capacity(1)
  from let attempt := 0 until result /= nil or attempt = max_attempts do
    if attempt > 0 then
      sleep(backoff(attempt))
    end
    let deadline := now() + 100
    admit(route(shards, id), create Payment.make(id, amount, deadline, reply))
    if ?reply.receive(100) as answer then
      if answer /= "busy" then
        result := answer
      end
    end
    attempt := attempt + 1
  end
end
```

`receive(100)` is the timeout: it gives `nil` if no reply comes within 100 ms. The result is a detachable type denoted as `?String` (i.e., it could be either a `String` or `nil`) because the client may run out of attempts, and the caller then has to decide what to do. A client that retried for ever would only hide the failure.

The wait between attempts matters as much as the retry. If every client retries right away, a service that slowed down under load gets the same load again, all at once. Waiting longer after each failure (*exponential backoff*) spreads the retries out over time. Making each wait random (*jitter*) stops clients that failed together from retrying together:

```nex
function backoff(attempt: Integer): Integer
  note "A random wait below a ceiling that doubles with each attempt."
require
  retrying: attempt >= 1
do
  let ceiling := (50 * 2 ^ attempt).min(2000)
  result := (random_real() * ceiling.to_real).floor
ensure
  bounded: 0 <= result and result < 2000
end
```

A fixed 100 ms timeout is a simplification. TCP measures the round-trip time as it goes and sets its timeout from the average and the spread. A service can do the same by setting timeouts from observed latency percentiles rather than from a guess.

## Backpressure and load shedding

A queue with no limit doesn't make a server faster. It only delays the moment the server falls over, and meanwhile every request waits longer. A buffered channel has a fixed capacity, and that capacity is the server's limit:

```nex
let queue: Channel[Payment] := create Channel[Payment].with_capacity(64)
```

When the queue is full, `send` waits. That is *backpressure*: a fast producer is slowed to the speed of the consumer, the way TCP's receive window stops a fast sender from overrunning a slow receiver.

Waiting isn't always the right answer. Most callers of a payment service would rather hear "busy" right away than wait an unknown time. `try_send` either puts the value in the queue at once or refuses, so the front door can turn work away at once:

```nex
function admit(queue: Channel[Payment], p: Payment)
do
  if not queue.try_send(p) then
    p.reply.send("busy")
  end
end
```

The client treats `"busy"` as it treats a timeout: it backs off and tries again. `send(v, ms)` lies between the two, and waits for room only up to a limit.

A request can also become useless while it waits. If the client gave up 50 ms ago, the server that finally takes the request off the queue does work nobody will read. That's why each `Payment` carries a `deadline`, and why `serve` checks it before doing anything. When one service calls another, the deadline should go with the call, so every service along the way knows how much time is left.

## Adapting to load

How many requests should a client have in flight at once? Any fixed number is wrong at some point: too low when the service is idle and too high when it is struggling. TCP answers the same question for packets with *additive increase, multiplicative decrease*. It grows its window by a small step while things go well, and cuts it sharply, classically by half, when a packet is lost. Every sender follows this rule on its own, and together they keep the network from congestion collapse. Netflix's `concurrency-limits` library applies TCP's congestion-control algorithms to service calls, treating a service's concurrency limit as a congestion window. Besides AIMD, it has limiters that watch latency and cut the limit as soon as requests start to queue, before any fail.

Here is a simplified limiter as a Nex class:

```nex
class Limiter
  note "Additive-increase, multiplicative-decrease limit on requests in flight."
create
  make(ceiling: Integer)
  require
    positive: ceiling > 0
  do
    this.ceiling := ceiling
    limit := 1
  end
feature
  limit: Integer
  ceiling: Integer
  in_flight: Integer

  try_acquire: Boolean
    note "Take a slot if fewer than `limit` requests are in flight."
  do
    if in_flight < limit then
      in_flight := in_flight + 1
      result := true
    end
  ensure
    taken: result implies in_flight = old in_flight + 1
    refused: not result implies in_flight = old in_flight
  end

  release(succeeded: Boolean)
    note "Give the slot back, and grow or cut the limit by how it went."
  require
    holding: in_flight > 0
  do
    in_flight := in_flight - 1
    if succeeded then
      limit := (limit + 1).min(ceiling)
    else
      limit := (limit / 2).max(1)
    end
  ensure
    slot_returned: in_flight = old in_flight - 1
    grew: succeeded implies limit >= old limit
    cut: not succeeded implies limit <= old limit
  end
invariant
  limit_in_range: 1 <= limit and limit <= ceiling
  count_valid: in_flight >= 0
end
```

After a cut, `in_flight` can be above `limit` for a while. That is deliberate: requests already sent are left to finish, and no new one starts until the count drops below the new limit.

Code like this is easy to get slightly wrong, so I ran [`nex check`](nex-check.html) on it. With `.min(ceiling)` left out, it finds the shortest way to break the invariant in three calls:

```text
  FAIL  Class invariant `limit_in_range` does not hold after Limiter.release
        shortest example found (3 steps):
        let o1 := create Limiter.make(1)
        let r1 := o1.try_acquire
        o1.release(true)    -- Class invariant violation: limit_in_range
```

The limiter is a mutable object, so it must belong to one task: the one that sends the requests and reads the replies. That leads to the next pattern.

## State lives with its owner

A router doesn't know what connections pass through it. All the state of a TCP connection is kept at its two ends, so when a router fails, no connection is lost; the packets simply take another path. The only state lost is that of a party that has itself failed, and nobody else needed it.

For services, this means:

- An instance that keeps no state can be replaced, restarted or copied freely.
- State that must exist has exactly one owner, and everyone else reaches it by sending a message.

In the example, each ledger belongs to one `serve` task, and no other task changes it. This is more than tidiness. In Nex, a program whose tasks race on a shared mutable object has undefined behaviour. Well-behaved tasks talk through channels, or through atomics and mutexes.

To scale, run more owners and give each a slice of the state. Each shard is a queue with its own ledger behind it, and `route` sends each payment id to the same shard every time:

```nex
let shards: Array[Channel[Payment]] := []
let ledgers: Array[Ledger] := []
let servers: Array[Task] := []
repeat 4 do
  let queue: Channel[Payment] := create Channel[Payment].with_capacity(64)
  let ledger := create Ledger.make
  shards.add(queue)
  ledgers.add(ledger)
  servers.add(spawn do
    serve(queue, ledger)
  end)
end

function route(shards: Array[Channel[Payment]], id: String): Channel[Payment]
do
  result := shards.get(id.hash.abs % shards.length)
end
```

Routing by key is what keeps the idempotency key working: a retry goes to the shard that remembers the first attempt. Sending three payments, one of them twice, gives one entry per payment. The main task reads the ledgers only after `await_all` has seen every server stop, so it never reads a ledger while its owner might still change it:

```nex
print(pay(shards, "order-17", 250, 5))
print(pay(shards, "order-18", 100, 5))
print(pay(shards, "order-17", 250, 5))
await_all(servers)
print(ledgers.map(fn (l) => l.balance))
```

```text
"accepted order-17"
"accepted order-18"
"accepted order-17"
[0, 250, 0, 100]
```

The same structure, with more levels, gives a *cell-based architecture*. A top-level router knows only which cell owns a range of keys, and each cell routes within itself, the way one Internet route stands for a whole block of addresses.

With `route` in place, the `Limiter` from the previous section can be put to work. `pay_all` sends a batch of payments from one task and keeps as many in flight as the limiter allows. When the limiter refuses, it waits for the oldest reply. A reply counts as a success, and a timeout or `"busy"` as a failure. To keep the example short, failed payments are not retried.

```nex
function pay_all(shards: Array[Channel[Payment]], ids: Array[String], limiter: Limiter)
do
  let waiting: Array[Payment] := []
  from let next := 0 until next = ids.length and waiting.is_empty do
    if next < ids.length and limiter.try_acquire then
      let reply: Channel[String] := create Channel[String].with_capacity(1)
      let p := create Payment.make(ids.get(next), 100, now() + 100, reply)
      admit(route(shards, p.id), p)
      waiting.add(p)
      next := next + 1
    else
      let p := waiting.get(0)
      waiting.remove(0)
      if ?p.reply.receive((p.deadline - now()).max(1)) as answer then
        limiter.release(answer /= "busy")
      else
        limiter.release(false)
      end
    end
  end
end
```

Printing `limiter.limit` after each reply, for a batch of 60 payments, gave the sawtooth that AIMD is known for: `2 3 4 2 3 4 2 3 4 2 1 2 3 1 …`. The limit never settles, because our server loses 30% of its replies at random, and a limiter that counts failures can't tell a random loss from an overloaded server. TCP has the same problem on lossy wireless links. It is one reason for limiters that also watch latency.

## State that expires

Routing tables, DNS answers and service registries hold *soft state*: an entry lasts only as long as someone keeps refreshing it. When an instance dies, its entry goes away on its own, and nobody has to notice the death and clean up. A lease works the same way, and so does a heartbeat. In Nex, the timeout on `receive` is all that is needed to watch one:

```nex
function watch(heartbeats: Channel[String], ttl: Integer)
do
  from let alive := true until not alive do
    if ?heartbeats.receive(ttl) as beat then
      print("alive: " + beat)
    else
      alive := false
      print("no heartbeat for " + ttl + " ms: out of rotation")
    end
  end
end
```

Here an instance sends three heartbeats, 100 ms apart, and then stops, as a crashed instance would. Nobody tells the watcher that the instance has gone. It finds out because the heartbeats stop arriving:

```nex
let heartbeats: Channel[String] := create Channel[String].with_capacity(1)
spawn do
  repeat 3 do
    heartbeats.send("payments-1")
    sleep(100)
  end
end
watch(heartbeats, 300)
```

```text
"alive: payments-1"
"alive: payments-1"
"alive: payments-1"
"no heartbeat for 300 ms: out of rotation"
```

Soft state keeps working when the control plane fails. If the registry stops answering, clients keep the last list of instances they had, and the data plane goes on serving. AWS calls this *static stability*: a system that keeps working, with what it already knows, while the parts that change it are down.

## A small, stable contract

The Internet has one small agreement at its centre: IP. Everything above it and everything below it has changed many times, because the agreement in the middle hasn't. A service architecture benefits from the same thing, a small agreement that every service speaks, such as a request envelope with an id, a deadline and a reply address, or a shared event format.

In Nex that agreement can be written as a deferred class with contracts, as shown in [When Code Is Cheap, Design the Promises](when-code-is-cheap.html). The implementations on either side can then change as often as they like, and `nex check` will tell whether each one still keeps the contract.

## Where these patterns stop working

The Internet's design assume things that a service architecture doesn't always offer.

### Retries multiply

A TCP connection has two ends, and only one of them retransmits. A service call often goes through several services, and if each one retries, the retries multiply. With three attempts at each of five levels, one failure at the bottom can turn into 3⁵ = 243 calls. The usual fixes:

- Retry at one level only, usually the one closest to the user.
- Give each client a retry budget. The Google SRE book describes allowing retries only while they make up less than 10% of a client's requests.
- Pass the deadline down, so that no service retries for a caller that has already given up.

### Not every client cooperates

TCP congestion control works because senders slow down of their own accord. A buggy client inside your company won't. So the server must protect itself: bounded queues, `try_send` and quotas per client work whatever the client does. A `Limiter` in each client is a courtesy. Load shedding at the server is the guarantee.

### Delivered is not done

A TCP acknowledgement means the bytes reached the other machine, not that the program there did anything with them. Channels make this concrete. When `send` returns on a buffered channel, the value is in the buffer. On an unbuffered channel, `send` returns once a receiver has taken the value. In neither case has the payment been made. The acknowledgement that counts is the reply that comes back after the work is done, which is why every `Payment` carries a reply channel. In a real system the same idea shows up as the outbox pattern, sagas and reconciliation jobs.

### Shared state is a different problem

The Internet hardly ever needs two places to agree on a value. Services need it all the time. Keeping the edges stateless and each piece of state in one place helps a lot. But once the owner must be replicated, the questions are about consensus and consistency, and that means Raft, CRDTs and the trade-offs of CAP. Nothing in this post answers them.

### Order costs throughput

A single channel delivers in order, and so does a TCP connection. That order is why one slow message holds up every message behind it, the problem QUIC was designed to fix. Most systems need order only within a key: the events of one account, not of all accounts. Routing by key, as `route` does, gives each key its own order and lets the shards go at their own speed.

### Be strict in what you accept

"Be liberal in what you accept" served the early Internet well, but tolerant parsers became a source of security bugs and of habits nobody could later remove. [RFC 9413](https://www.rfc-editor.org/rfc/rfc9413) revisits it. A JSON object with the same key twice is a good example: one parser keeps the first value, another the last, and two services read the same message differently. Since 0.8.3, Nex's `Json` rejects such an object. Preconditions belong at a service's boundary for the same reason. Reject a malformed request clearly and at once, and let the version number of the contract say which changes are allowed.

### Stable contracts harden

The other side of a small, stable agreement is that it becomes very hard to change. IPv6 has taken decades to replace IPv4 because so much depends on IPv4. Give a shared contract a version and a place for extensions from the start, while changing it is still cheap.

## Summary

The patterns that carry over are these:

- Correctness at the endpoints, with idempotency keys to make retries safe.
- Timeouts, and retries with backoff and jitter.
- Bounded queues, load shedding and deadlines.
- Limits that adapt to how the service is doing.
- State owned in one place, split into shards by key.
- State that expires unless it is refreshed.
- A small contract that everything speaks.

Tasks and channels express each of them directly: `receive(ms)` is a timeout, `with_capacity(n)` a bounded queue, `try_send` load shedding, a reply channel an acknowledgement. The patterns have nothing to say about deep call chains, clients that don't cooperate, or state that must be replicated. Those need tools of their own.
