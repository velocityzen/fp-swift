# fp-swift

[![Swift](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Fvelocityzen%2Ffp-swift%2Fbadge%3Ftype%3Dswift-versions)](https://swiftpackageindex.com/velocityzen/fp-swift)
[![Platforms](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Fvelocityzen%2Ffp-swift%2Fbadge%3Ftype%3Dplatforms)](https://swiftpackageindex.com/velocityzen/fp-swift)
[![Documentation](https://img.shields.io/badge/documentation-DocC-purple)](https://swiftpackageindex.com/velocityzen/fp-swift/documentation/fp)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

fp-swift adds functional helpers to Swift's own `Result`, `Optional` and `Array` types, for sync and async code. Chain steps that can fail, recover from errors, run work in parallel, and retry. Swift has no higher-kinded types yet, so this is a set of helpers, not a full functional programming library.

## Contents

- [Installation](#installation)
- [Quick start](#quick-start)
- [Pipe operators](#pipe-operators)
- [Working with results](#working-with-results)
- [Recovering from failures](#recovering-from-failures)
- [Optionals](#optionals)
- [Do notation](#do-notation)
- [Async results](#async-results)
- [Arrays](#arrays)
- [Combining results](#combining-results)
- [Racing and timeouts](#racing-and-timeouts)
- [Async sequences of results](#async-sequences-of-results)
  - [Reading a sequence into one value](#reading-a-sequence-into-one-value)
  - [In a cancelled task](#in-a-cancelled-task)
- [Concurrent mapping](#concurrent-mapping)
  - [Keeping the source order](#keeping-the-source-order)
  - [In the order they finish](#in-the-order-they-finish)
- [Repeating](#repeating)
- [Retrying](#retrying)
  - [Retry only some failures](#retry-only-some-failures)
  - [Wait as long as the failure asks](#wait-as-long-as-the-failure-asks)
  - [Use the retry status](#use-the-retry-status)
  - [Built-in policies](#built-in-policies)
  - [Jitter](#jitter)
  - [Write your own policy](#write-your-own-policy)
  - [Check a policy](#check-a-policy)
  - [Clock, cancellation and actors](#clock-cancellation-and-actors)
- [API reference](#api-reference)
- [Benchmarks](#benchmarks)
- [License](#license)

## Installation

Requirements:

- Swift 6.3 or later
- macOS, iOS, tvOS, watchOS or visionOS 26 or later, or Linux

Add the package to `Package.swift`:

```swift
dependencies: [
    .package(
        url: "https://github.com/velocityzen/fp-swift.git",
        from: "4.3.0"
    ),
],
```

Then add the products your target uses:

```swift
.target(
    name: "MyApp",
    dependencies: [
        .product(name: "FP", package: "fp-swift"),
        // Only if you need retries:
        .product(name: "FPRetry", package: "fp-swift"),
    ]
),
```

`FPRetry` does not depend on `FP`, so a target that only retries can use it alone.

## Quick start

```swift
import FP

enum AppError: Error {
    case notANumber(String)
}

func parse(_ text: String) -> Result<Int, AppError> {
    .fromOptional(Int(text), error: .notANumber(text))
}

let doubled = parse("21")
    .tap { n in print("parsed", n) }  // prints "parsed 21"
    .map { n in n * 2 }
    .getOrElse(0)                     // 42
```

`Result` is Swift's own type. fp-swift adds methods like `tap` and `getOrElse` to it. A failure skips the steps that change values, so `parse("x")` gives 0.

## Pipe operators

`x |> f` calls `f(x)`. A chain of them reads in the order the steps run:

```swift
func double(_ n: Int) -> Int { n * 2 }
func label(_ n: Int) -> String { "#\(n)" }

let text = 5 |> double |> label  // "#10"
```

`|>>` passes the value as the second argument, and `|>>>` as the third:

```swift
func add(_ a: Int, _ b: Int) -> Int { a + b }

let sum = 2 |>> (add, 10)  // add(10, 2), so 12
```

The operators also take `async` functions. A chain becomes `async` when one of its steps is:

```swift
let page = await id
    |> normalize  // sync
    |> loadUser   // async
    |> render     // sync
```

The operators bind looser than arithmetic and `??`, but tighter than comparisons and `&&`. So the whole expression on the left goes into the function:

```swift
1 + 2 |> double   // double(3), not 1 + double(2)
x |> double == 6  // (x |> double) == 6
```

## Working with results

fp-swift adds these methods to `Result`:

| Method                        | What it does                                                 |
| ----------------------------- | ------------------------------------------------------------ |
| `tap { value in … }`          | Runs a side effect on a success. The result does not change. |
| `tapError { error in … }`     | Runs a side effect on a failure.                             |
| `finally { … }`               | Runs a side effect in both cases.                            |
| `as(value)`                   | Replaces the success value with `value`.                     |
| `asUnit()`                    | Replaces the success value with `()`.                        |
| `isSuccess`, `isFailure`      | `true` for a success, or for a failure.                      |
| `match(onSuccess, onFailure)` | Turns both cases into one value.                             |

```swift
let greeting = fetchUser(id: 1)
    .tap { user in cache.save(user) }
    .tapError { error in log(error) }
    .match(
        { user in "Hello, \(user.name)" },
        { error in "Error: \(error)" }
    )
```

`match` also takes plain values: `result.match("ok", "error")`.

`tap` and `tapError` also take a closure that throws, or one that returns a `Result`. Then an error from the closure becomes the failure.

A chain can end with `tap`, `tapError` or `finally` and not use the result:

```swift
fetchUser(id: 1)
    .tap { user in cache.save(user) }
    .tapError { error in log(error) }
    .finally { spinner.stop() }
```

The versions whose closure throws or returns a `Result` cannot end a chain this way. Their result can hold the closure's failure, so Swift warns when it is not used.

## Recovering from failures

| Method                       | Gives                                                                     |
| ---------------------------- | ------------------------------------------------------------------------- |
| `alt { otherResult }`        | `self` if it is a success, or else the other `Result`.                    |
| `orElse { error in result }` | Like `alt`, but the closure gets the error and can change its type.       |
| `getOrElse(value)`           | The success value, or `value`.                                            |
| `getOrElse { error in … }`   | The success value, or a value made from the error.                        |
| `getOrExit()`                | The success value, or prints the error and exits. For command-line tools. |
| `orExit()`                   | Nothing, or prints the error and exits.                                   |

```swift
let user = fetchUser(id: 1)
    .alt { fetchCachedUser(id: 1) }
    .getOrElse(.guest)
```

In a command-line tool:

```swift
let config = loadConfig().getOrExit()
// On a failure, prints "Error: <error>" to stderr and exits with 1.
```

`getOrExit(prefix:exitCode:)` and `getOrExit { error in message }` change the message and the exit code. `orExit` takes the same arguments.

## Optionals

`Result.fromOptional` turns an `Optional` into a `Result`:

```swift
let result: Result<User, AppError> =
    .fromOptional(cachedUser, error: .notFound)
```

To make the error only when it is needed, pass a closure: `.fromOptional(cachedUser) { .notFound }`.

fp-swift also adds a few methods to `Optional`:

```swift
let name: String? = nil

name.match({ n in "Hi, \(n)" }, "Hi, guest")  // "Hi, guest"
name.orElse(nickname)     // the first value that is not nil
name.getOrElse("guest")   // like ??
```

`mapAsync`, `flatMapAsync`, `orElseAsync` and `getOrElseAsync` take async closures. `finally` runs a side effect in both cases.

## Do notation

`ResultDo` chains steps that need the values of the steps before them. `bind` adds a step that returns a `Result`, and `let` adds a plain value. Each closure gets all the values so far. The chain stops at the first failure.

```swift
func order(userID: Int, itemID: Int) -> Result<Order, AppError> {
    ResultDo<AppError>()
        .bind { fetchUser(id: userID) }
        .bind { user in fetchItem(id: itemID) }
        .let { user, item in item.price * user.discount }
        .map { user, item, price in
            Order(user: user, item: item, price: price)
        }
}
```

`bindAsync` and `letAsync` take async closures. You can mix them with `bind` and `let` in one chain. A chain holds up to 10 values.

## Async results

`mapAsync`, `flatMapAsync`, `mapErrorAsync`, `tapAsync`, `tapErrorAsync`, `altAsync` and the other `Async` methods take async closures:

```swift
func profile(id: Int) async -> Result<Profile, AppError> {
    await fetchUser(id: id)
        .tapAsync { user in await analytics.track(user) }
        .flatMapAsync { user in await loadProfile(of: user) }
}
```

To call async code that throws, use `Result.fromAsync`. The failure type is then `any Error`:

```swift
let data = await Result.fromAsync {
    try await loadData()
}
```

`Result.fromTask(task)` waits for a `Task` and turns its value or error into a `Result`.

`finallyAsync` runs its action in a cancelled task too, and the action sees the cancellation. To let a cleanup finish anyway, for example closing a connection, run it in `withTaskCancellationShield`.

## Arrays

| Method                                        | What it does                                                                |
| --------------------------------------------- | --------------------------------------------------------------------------- |
| `traverse { element in result }`              | Turns each element into a `Result`. Gives all values, or the first failure. |
| `traverseAsync { … }`                         | The same with an async closure, one element at a time.                      |
| `traverseAsync(concurrency: n) { … }`         | Runs up to `n` closures at the same time. See below.                        |
| `separate()`                                  | Splits `[Result]` into `(successes, failures)`.                             |
| `successes()`, `failures()`                   | One side of `[Result]`.                                                     |
| `compact()`                                   | Removes the `nil` elements of `[T?]`.                                       |
| `sequence()`                                  | Turns `[T?]` into `[T]?`. It is `nil` if any element is `nil`.              |
| `mapAsync`, `flatMapAsync`, `compactMapAsync` | `map`, `flatMap` and `compactMap` with an async closure.                    |

```swift
let ids = [1, 2, 3]

let users = ids.traverse { id in fetchUser(id: id) }
// .success([User]), or the first failure

let loaded = await ids.traverseAsync(concurrency: 4) { id in
    await loadUser(id: id)
}
```

With `concurrency:`, the values keep the array order. When elements fail, it gives the failure of the first one in the array, and cancels the closures that still run.

With `concurrency:` above 1, the closures run in child tasks. In Swift 6.4.2, a `withTaskCancellationShield` around the call keeps out a cancellation that came before it, but not one that comes while it runs.

## Combining results

`flatten` combines up to 10 results into one result of a tuple. It gives the first failure, if there is one:

```swift
let both = flatten(fetchUser(id: 1), fetchSettings(id: 1))
// Result<(User, Settings), AppError>
```

`withAll` does the same with async calls, and runs them at the same time. The first failure returns at once and cancels the other calls:

```swift
let home = await withAll(
    await loadUser(id: 1),
    await loadMessages(id: 1)
)
// Result<(User, [Message]), AppError>
```

## Racing and timeouts

`withAny` runs async calls at the same time and gives the first success. A failure does not win: the other calls keep running. The winner cancels the rest. When all fail, it gives the last failure.

```swift
let data = await withAny(
    await download(from: primary),
    await download(from: backup)
)
```

For a number of calls known only at run time, pass an array of closures. It must not be empty.

To take the first call to finish, even when it fails, wrap each result in a success and `get()` the one that wins:

```swift
let first = await withAny(
    Result<_, Never>.success(await download(from: primary)),
    Result<_, Never>.success(await download(from: backup))
).get()
```

`withTimeout` gives the result of an async call, or a failure when the time runs out. Then it cancels the call. A failure that comes in time is returned as it is.

```swift
let profile = await withTimeout(.seconds(5), failingWith: .timeout) {
    await loadProfile(id: 1)
}
```

Cancellation stops only code that checks for it, like `Task.sleep` and `URLSession` calls. A long loop with no `await` runs to its end.

`withAll`, `withAny` and `withTimeout` run each call in a child task. In Swift 6.4.2, `withTaskCancellationShield` covers them only in part. A task cancelled before the call runs them as if it were not cancelled. But a task cancelled while they run still cancels the child tasks, although [SE-0504](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0504-task-cancellation-shields.md) says that it must not. `withTimeout` can then return its timeout failure at once.

## Async sequences of results

For an `AsyncSequence` of `Result`s, fp-swift adds `successes()`, `failures()`, `map`, `mapError`, `flatMap`, `tap`, `tapError` and their `Async` versions. Each one works on one side, and the other side passes through:

```swift
let names = events
    .tapError { error in log(error) }
    .mapAsync { id in await loadName(id) }
    .successes()

for await name in names {
    show(name)
}
```

`AsyncStream.success(value)` and `.failure(error)` make a stream of one result. On a continuation, `success`, `failure`, `finishWithSuccess` and `finishWithFailure` add results:

```swift
let stream = AsyncStream<Result<Int, AppError>> { continuation in
    continuation.success(1)
    continuation.finishWithFailure(.timeout)
}
```

`asResults()` turns a sequence that throws into a sequence of results. Each element becomes a success, and the error that ends the sequence becomes a last failure, with the same error type. The new sequence does not throw, so reading it needs no `try`:

```swift
let lines = await url.lines.asResults().toResult()
// Result<[String], any Error>: every line, or the error it threw
```

### Reading a sequence into one value

These read a sequence of results and return one value. Each one stops reading where the table says:

| Method                          | Returns                                                              | Stops reading           |
| ------------------------------- | -------------------------------------------------------------------- | ----------------------- |
| `toResult()`                    | `Result<[Success], Failure>`: all values, or the first failure       | at the first failure    |
| `toArray()`                     | `[Result<Success, Failure>]`: every element                          | at the end              |
| `separate()`                    | `([Success], [Failure])`: every value and every error                | at the end              |
| `reduce(initial, combine)`      | `Result<U, Failure>`: all values combined into one                   | at the first failure    |
| `reduce(into: initial, update)` | `Result<U, Failure>`: all values added into one value, in place      | at the first failure    |
| `first()`                       | `Result<Success, Failure>?`: the first element                       | after the first element |
| `firstSuccess()`                | `Success?`: the first value                                          | at the first success    |
| `firstError()`                  | `Failure?`: the first error                                          | at the first failure    |
| `firstSuccessOrLastError()`     | `Result<Success, Failure>?`: the first value, or else the last error | at the first success    |
| `last()`                        | `Result<Success, Failure>?`: the last element                        | at the end              |
| `lastSuccess()`                 | `Success?`: the last value                                           | at the end              |
| `lastError()`                   | `Failure?`: the last error                                           | at the end              |

```swift
let users = await ids
    .mapAsyncOrdered(concurrency: 8) { id in await loadUser(id: id) }
    .toResult()
```

Rules:

- `firstSuccessOrLastError()` follows the rule of `withAny`: the first success wins, and when nothing succeeds, the last failure is the result.
- When one of them stops reading, the stages before it stop too. A concurrent map stops reading its source and cancels the transforms still running. It does not wait for them to stop.
- The ones that stop at the end never return for a sequence that never ends, like `withRepeat`.
- They throw only what the sequence throws. A sequence that cannot throw needs no `try`.
- `toResult()` can run a sequence only for what its stages do, like a `tap`, without using its result. It still stops at the first failure.

### Stopping at a failure or a success

`get()` reads a sequence of results the way `Result.get()` reads one result: it gives the values, and throws the first failure with its own error type. It is there for sequences that do not throw themselves:

```swift
do throws(AppError) {
    let users = ids.mapAsyncOrdered(concurrency: 8) { id in
        await loadUser(id: id)
    }
    for try await user in users.get() {
        show(user)
    }
} catch {
    report(error)  // the first failure; reading stops there
}
```

`untilFailure()` and `untilSuccess()` keep the results, and end after the first failure or the first success, including it:

```swift
let status = await withRepeat(interval: .seconds(1)) {
    await checkJob()
}
.untilSuccess()
.last()  // the first success, or the last failure if it stopped
```

After the element they stop at, these three read the sequence no more, so a concurrent map before them stops too.

### In a cancelled task

In a cancelled task, many sequences end early instead of throwing: `AsyncStream`, `withRepeat` and the concurrent maps all stop. A sink that reads to the end then returns what it read so far, and that looks like a complete result. This is Swift's convention: the standard library's `reduce` and `contains` do the same.

To get a failure instead, put `failOnCancellation(with:)` before the sink:

```swift
let users = await ids
    .mapAsyncOrdered(concurrency: 8) { id in await loadUser(id: id) }
    .failOnCancellation(with: .cancelled)
    .toResult()  // .failure(.cancelled) in a cancelled task
```

- It checks for cancellation before each read and when the sequence ends. If the task is cancelled, it gives `.failure(error)` and ends, and does not read the sequence again.
- The failure is an element of the sequence's own error type. The sinks need no `try`, and they treat it like any other failure: `toResult` and `reduce` return it, and `toArray` and `last` end with it. The ones that skip failures, like `lastSuccess`, still return what they read.
- It cannot tell a sequence that ended because of the cancellation from one that ended just before it. It gives the failure in both cases.
- Inside `withTaskCancellationShield`, the task does not look cancelled, so every element passes through.

## Concurrent mapping

These map an async sequence with an async transform. Up to `concurrency` transforms run at the same time. The default is 1: one at a time.

| Operators                                                                | Results come out         |
| ------------------------------------------------------------------------ | ------------------------ |
| `mapAsyncOrdered`, `flatMapAsyncOrdered`, `compactMapAsyncOrdered`       | in source order          |
| `mapAsyncUnordered`, `flatMapAsyncUnordered`, `compactMapAsyncUnordered` | in the order they finish |

Rules:

- No new element is read while `concurrency` elements are being transformed or waiting for the consumer. So a slow consumer pauses the source.
- When the consumer stops, reading stops and running transforms are cancelled.
- Inside `withTaskCancellationShield`, cancelling the consumer's task does not stop the stream.
- On a sequence of `Result`s, `map…` and `flatMap…` change only the successes. Failures pass through in their place.
- `compactMap…` drops `nil` results. Its `passthrough:` gives a result without the transform, for example a cache hit.

For an all-or-nothing pass over an array, use `traverseAsync(concurrency:)` instead (see [Arrays](#arrays)).

### Keeping the source order

```swift
let images = refs.mapAsyncOrdered(concurrency: 8) { ref in
    await downloader.fetch(ref)
}

for await image in images {
    render(image)
}
```

A slow transform holds back the results after it, but not the work: later elements are still transformed, and their results wait. `bufferLimit:` caps how many results can wait, for example when the source never ends:

```swift
refs.mapAsyncOrdered(concurrency: 8, bufferLimit: 64) { ref in
    await downloader.fetch(ref)
}
```

A `bufferLimit` below `concurrency - 1` also lowers how many transforms run at the same time.

### In the order they finish

Each result comes out when its transform finishes, so a slow element holds back only itself:

```swift
let thumbs = photos.mapAsyncUnordered(concurrency: 8) { photo in
    await renderer.thumbnail(for: photo)
}

for await thumb in thumbs {
    gallery.insert(thumb)
}
```

## Repeating

`withRepeat` runs an operation again and again, and gives its results as an async sequence. The first one comes at once:

```swift
let statuses = withRepeat(interval: .seconds(5)) {
    await fetchStatus()
}

for await status in statuses {
    show(status)
}
```

Each later call starts 5 seconds after the one before it started. If those 5 seconds are already over when the loop asks for the next status, the call starts at once. Nothing runs until the loop asks, so a slow loop or a slow call never makes calls pile up.

To count the 5 seconds from when a call finishes instead, pass `from: .finish`. Then there are at least 5 seconds between the end of one call and the start of the next, however long the calls take:

```swift
let statuses = withRepeat(interval: .seconds(5), from: .finish) {
    await fetchStatus()
}
```

The operation can be sync or async, and it runs on the loop's actor. It cannot throw. To go on after a failure, return a `Result`, and use `successes()`, `tapError` and the other operators for sequences of results:

```swift
let users = withRepeat(interval: .seconds(30)) {
    await loadUser(id: 1)
}
.tapError { error in log(error) }
.successes()

for await user in users {
    show(user)
}
```

Rules:

- The sequence never ends by itself. Cancelling the loop's task ends it, and stops a wait at once. A running call sees the cancellation only if it checks for it, and its element still comes out.
- Inside `withTaskCancellationShield`, cancelling the loop's task does not stop the sequence.
- Each `for await` loop over the sequence makes its own calls, and its first element comes at once.
- `withRepeat` waits on a `ContinuousClock`. To test code that repeats without waiting, pass a clock that does not really wait as `clock:`.

## Retrying

`FPRetry` retries async operations that return a `Result`. It is based on [retry-ts](https://github.com/gcanti/retry-ts).

A `RetryPolicy` decides two things after each failure: whether to retry, and how long to wait first. Create a policy once and use it in many places.

```swift
import FPRetry

// Wait up to 200ms, 400ms, 800ms and so on, but never more
// than 2s. Retry at most 5 times. Each wait is random (jitter).
let apiPolicy = RetryPolicy.exponentialBackoff(.milliseconds(200))
    .and(.limitRetries(5))
    .capDelay(.seconds(2))
    .jitter()

let user = await withRetry(apiPolicy) { await loadUser(id: 1) }
// Result<User, APIError>
```

`withRetry` returns the first success. If every attempt fails, it returns the last failure. It never retries a success.

### Retry only some failures

Some failures can pass on the next try, for example a timeout. Others fail every time, for example "not found". Use `while:` to choose which failures to retry: return `true` to retry. Without `while:`, every failure is retried.

You usually put this rule on your error type. `isTransient` is not part of FPRetry. You write it:

```swift
enum APIError: Error, Equatable {
    case timeout
    case rateLimited(retryAfter: Duration?)
    case server(status: Int)
    case notFound

    /// True when the request can succeed if we try again.
    var isTransient: Bool {
        switch self {
            case .timeout, .rateLimited: true
            case .server(let status): status >= 500
            case .notFound: false
        }
    }
}

let user = await withRetry(apiPolicy, while: \.isTransient) {
    await loadUser(id: 1)
}
```

`\.isTransient` is a key path, used as a function. You can also write a closure: `while: { $0 != .notFound }`.

### Wait as long as the failure asks

Some failures say how long to wait. A server that answers 429 or 503 can send a `Retry-After` header. Pass `requestedDelay:` to read that wait from the failure, and add `.requestedDelay` to the policy with `and`:

```swift
extension APIError {
    /// The wait from the Retry-After header, if the server sent one.
    var retryAfter: Duration? {
        guard case .rateLimited(let wait) = self else { return nil }
        return wait
    }
}

let serverPolicy = apiPolicy.and(.requestedDelay)
    .limitRetriesByDelay(.seconds(30))

let user = await withRetry(
    serverPolicy,
    while: \.isTransient,
    requestedDelay: \.retryAfter
) {
    await loadUser(id: 1)
}
```

`and` waits the longer of the two waits, so `serverPolicy` waits at least as long as the server asks. When the server asks for nothing, it waits as `apiPolicy` says. `limitRetriesByDelay` gives up when the server asks for more than 30 seconds.

Put `.and(.requestedDelay)` after `capDelay` and `jitter`, or they shorten the wait the server asked for.

FPRetry does not read HTTP headers. Your error type turns the header into a `Duration`, as `retryAfter` does here. The wait does not have to come from a server: any failure can ask for one.

### Use the retry status

The action can take a `RetryStatus`, which tells you which attempt is running:

```swift
let user = await withRetry(apiPolicy) { status in
    print("attempt", status.iteration + 1)
    return await loadUser(id: 1)
}
```

`RetryStatus` has four values:

- `iteration`: the number of retries so far. It is `0` on the first attempt.
- `cumulativeDelay`: the total time waited so far.
- `previousDelay`: the last wait. It is `nil` on the first attempt.
- `requestedDelay`: the wait the last failure asked for, from `requestedDelay:`. It is `nil` on the first attempt, and when the failure asked for no wait.

### Built-in policies

| Policy                                 | Wait before each retry                              | Stops                                          |
| -------------------------------------- | --------------------------------------------------- | ---------------------------------------------- |
| `.limitRetries(n)`                     | no wait                                             | after `n` retries                              |
| `.constantDelay(d)`                    | `d`                                                 | never                                          |
| `.exponentialBackoff(d)`               | `d`, `2d`, `4d`, …                                  | never                                          |
| `.requestedDelay`                      | the wait the last failure asked for, or no wait     | never                                          |
| `p.and(q)`                             | the longer wait of `p` and `q`                      | when `p` or `q` stops                          |
| `p.capDelay(max)`                      | the wait of `p`, at most `max`                      | when `p` stops                                 |
| `p.limitRetriesByDelay(max)`           | the wait of `p`                                     | when the next wait is longer than `max`        |
| `p.limitRetriesByCumulativeDelay(max)` | the wait of `p`                                     | when the total wait is longer than `max`       |
| `p.jitter(range)`                      | the wait of `p`, times a random number from `range` | when `p` stops                                 |

`constantDelay`, `exponentialBackoff` and `requestedDelay` never stop by themselves. Combine them with a limit, for example `.and(.limitRetries(5))`.

### Jitter

When a server restarts, many clients fail at the same time. With the same policy, they also retry at the same time, and can overload the server again. Jitter makes each wait random, so the retries spread out.

The range holds multipliers, not durations:

| Call                 | Wait                                                   |
| -------------------- | ------------------------------------------------------ |
| `.jitter()`          | from 0 to the full wait. The same as `.jitter(0...1)`. |
| `.jitter(0.5...1)`   | from half the wait to the full wait                    |
| `.jitter(0.8...1.2)` | the wait, plus or minus 20%                            |

Put `jitter` after `capDelay`, and before `.and(.requestedDelay)`.

For tests that need the same random numbers every time, pass a seeded generator. The standard library has none, so write your own. SplitMix64 takes only a few lines. Here it is called `SeededGenerator`:

```swift
let testPolicy = RetryPolicy.exponentialBackoff(.milliseconds(200))
    .and(.limitRetries(5))
    .jitter(using: SeededGenerator(seed: 42))
```

The policy keeps the generator, and each use takes the next numbers. To get the same numbers again, create the policy again with the same seed.

### Write your own policy

A policy is a function from a `RetryStatus` to a `Duration?`. Return a duration to wait and retry, or `nil` to stop. Wrap the function in `RetryPolicy { status in … }`, and it works with the built-in policies:

```swift
// Retry the first time at once. Then wait 1 second each time.
let quickThenSlow = RetryPolicy { status in
    status.iteration == 0 ? .zero : .seconds(1)
}

let user = await withRetry(quickThenSlow.and(.limitRetries(3))) {
    await loadUser(id: 1)
}
// Waits: 0s, 1s, 1s, then stops
```

To reuse a policy, add a `static func` in an extension. Then you can write it with a leading dot, like the built-in ones:

```swift
extension RetryPolicy {
    /// Waits `step`, then `2 × step`, then `3 × step`, and so on.
    static func linearBackoff(_ step: Duration) -> RetryPolicy {
        RetryPolicy { status in step * (status.iteration + 1) }
    }
}

let linear = RetryPolicy.linearBackoff(.milliseconds(500))
    .and(.limitRetries(4))
    .capDelay(.milliseconds(1500))
// Waits: 0.5s, 1s, 1.5s, 1.5s, then stops
```

A modifier changes another policy. Write it as an instance method that calls `self(status)` to get the wait of the original policy. This one sets a minimum wait:

```swift
extension RetryPolicy {
    /// Waits at least `minimum` before each retry.
    func minimumDelay(_ minimum: Duration) -> RetryPolicy {
        RetryPolicy { status in
            self(status).map { delay in max(delay, minimum) }
        }
    }
}
```

When the original policy stops, `self(status)` returns `nil`, and `map` keeps it, so the modifier stops too.

### Check a policy

`dryRun()` lists the steps of a policy. It does not run anything and does not wait:

```swift
RetryPolicy.exponentialBackoff(.seconds(1))
    .and(.limitRetries(3))
    .dryRun()
    .map(\.previousDelay)
// [1s, 2s, 4s, nil]
```

`dryRun()` is lazy. For a policy that never stops, take only the first steps: `.dryRun().prefix(10)`.

### Clock, cancellation and actors

- `withRetry` waits on a `ContinuousClock`. To use another clock, for example a test clock that does not really wait, pass `clock:`.
- A wait of zero does not use the clock.
- When the task is cancelled, `withRetry` stops and returns the last failure. Inside `withTaskCancellationShield`, it keeps retrying.
- A wait is never less than zero or more than `RetryPolicy.maximumDelay`, so a long backoff never overflows.
- The action runs on the caller's actor, so code on `@MainActor` can use its own state in it.

## API reference

The operators are in [Pipe operators](#pipe-operators), and the retry API is in [Retrying](#retrying).

`Result`:

| Method                                             | What it does                              |
| -------------------------------------------------- | ----------------------------------------- |
| `tap`, `tapAsync`                                  | Runs a side effect on a success.          |
| `tapError`, `tapErrorAsync`                        | Runs a side effect on a failure.          |
| `finally`, `finallyAsync`                          | Runs a side effect in both cases.         |
| `mapAsync`, `flatMapAsync`, `mapErrorAsync`        | `map`, `flatMap` and `mapError`, async.   |
| `as`, `asUnit`                                     | Replaces the success value.               |
| `match`, `matchAsync`                              | Turns both cases into one value.          |
| `isSuccess`, `isFailure`                           | Checks the case.                          |
| `alt`, `altAsync`                                  | Replaces a failure with another `Result`. |
| `orElse`, `orElseAsync`                            | Makes a new `Result` from the error.      |
| `getOrElse`, `getOrElseAsync`                      | The value, or a fallback.                 |
| `getOrExit`, `orExit`                              | Exits the process on a failure.           |
| `Result.fromOptional`                              | Turns an `Optional` into a `Result`.      |
| `Result.fromAsync`                                 | Runs async code that throws.              |
| `Result.fromTask`                                  | Waits for a `Task`.                       |
| `ResultDo`: `bind`, `let`, `bindAsync`, `letAsync` | Do notation.                              |

Functions:

| Function      | What it does                                                  |
| ------------- | ------------------------------------------------------------- |
| `flatten`     | Combines up to 10 results into a result of a tuple.           |
| `withAll`     | The same for async calls, run at the same time.               |
| `withAny`     | The first success of async calls, run at the same time.       |
| `withTimeout` | The result of an async call, or a failure when time runs out. |
| `withRepeat`  | Repeats a call, and gives its results as an async sequence.   |

`Optional`:

| Method                        | What it does                         |
| ----------------------------- | ------------------------------------ |
| `match`, `matchAsync`         | Turns both cases into one value.     |
| `mapAsync`, `flatMapAsync`    | `map` and `flatMap`, async.          |
| `orElse`, `orElseAsync`       | The first value that is not `nil`.   |
| `getOrElse`, `getOrElseAsync` | The value, or a default (like `??`). |
| `finally`, `finallyAsync`     | Runs a side effect in both cases.    |

`Array`:

| Method                                        | What it does                               |
| --------------------------------------------- | ------------------------------------------ |
| `traverse`, `traverseAsync`                   | All values, or the first failure.          |
| `separate`, `successes`, `failures`           | Splits `[Result]`.                         |
| `compact`, `sequence`                         | Removes `nil` elements, or all or nothing. |
| `mapAsync`, `flatMapAsync`, `compactMapAsync` | `map`, `flatMap` and `compactMap`, async.  |

`AsyncSequence` and `AsyncStream`:

| Method                                                                     | What it does                                 |
| -------------------------------------------------------------------------- | -------------------------------------------- |
| `successes`, `failures`                                                    | One side of a sequence of results.           |
| `toResult`, `toArray`, `separate`, `reduce`, `first…`, `last…`             | Read a sequence of results into one value.   |
| `failOnCancellation(with:)`                                                | End with a failure if the task is cancelled. |
| `asResults()`                                                              | Turn a sequence that throws into results.    |
| `get()`                                                                    | Values, or throw the first failure.          |
| `untilFailure()`, `untilSuccess()`                                         | End after the first failure or success.      |
| `map`, `mapError`, `flatMap`, `tap`, `tapError` and their `Async` versions | Work on one side. The other passes through.  |
| `mapAsyncOrdered`, `flatMapAsyncOrdered`, `compactMapAsyncOrdered`         | Concurrent, in source order.                 |
| `mapAsyncUnordered`, `flatMapAsyncUnordered`, `compactMapAsyncUnordered`   | Concurrent, in the order they finish.        |
| `AsyncStream.success`, `AsyncStream.failure`                               | A stream of one result.                      |
| `success`, `failure`, `finishWithSuccess`, `finishWithFailure`             | Add a result on a continuation.              |

## Benchmarks

The benchmarks measure allocations, reference counting and time for the traversals, the concurrent maps and the parallel combinators. They are in their own package, in [`Benchmarks/`](Benchmarks/README.md):

```bash
cd Benchmarks && swift package benchmark
```

## License

Released under the [MIT License](LICENSE).
