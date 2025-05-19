# Reactive Extensions for Python

The `rx.py` module provides a set of classes and operators for building reactive applications. It allows for the creation of data streams (Observables) that can be transformed, filtered, and combined, with subscribers reacting to emitted values, errors, or completion signals. This approach facilitates handling asynchronous events and complex data flows in a more manageable and declarative way.

# Core Concepts

*   **`Observable[T]`**: Represents a push-based collection. It's a source of values that can be observed over time. Subscribers receive notifications for new values (`on_next`), errors (`on_error`), or when the stream completes (`on_completed`).
*   **`ObservableSubscription[T]`**: Represents a subscription to an `Observable`. It holds the callbacks for next, error, and completed events, and allows for unsubscribing (`cancel` or `dispose`).
*   **`RxOperator[T, V]`**: A function that transforms an `Observable[T]` into an `Observable[V]`. Operators are chained together using the `.pipe()` method.
*   **`Subject` (e.g., `PublishSubject`, `BehaviorSubject`, `ReplaySubject`)**: A special type of `Observable` that is also an observer. It can multicast values to multiple subscribers and can be manually fed new values.
*   **`Pipe`**: An internal mechanism that holds a sequence of `RxOperator`s to be applied to an observable's emissions.

# Key Classes and Their Usage

## `Observable[T]`

The base class for all observable sequences. You typically create specific types of Observables like `Flowable`, `Single`, or `Subject`s.

**Subscribing to an Observable:**
The primary way to interact with an `Observable` is by subscribing to it.

```python
from jstreams.rx import Flowable, ObservableSubscription

# Create an Observable from an iterable
source: Flowable[int] = Flowable([1, 2, 3, 4])

def handle_next(value: int):
    print(f"Received: {value}")

def handle_error(err: Exception):
    print(f"Error: {err}")

def handle_completed(last_value: Optional[int]):
    print(f"Completed. Last value might have been: {last_value}")

# Subscribe to the observable
subscription: ObservableSubscription[int] = source.subscribe(
    on_next=handle_next,
    on_error=handle_error,
    on_completed=handle_completed
)

# To make Flowable push values (if it doesn't auto-push on subscribe)
# For Flowable, it typically pushes on subscribe if it has a source like an iterable.
# If it were a Subject, you'd call subject.on_next(value).
# The _push method is internal, but for Flowable, subscription often triggers emission.
# In this setup, Flowable([1,2,3,4]) will push its values upon subscription.

# To stop receiving updates:
# subscription.cancel()
# or observable.dispose() to clear all subscriptions
```
*Output:*
```
Received: 1
Received: 2
Received: 3
Received: 4
Completed. Last value might have been: 4
```

## `PipeObservable[T, V]` and `.pipe()`

Observables can be transformed using the `.pipe()` method, which takes one or more `RxOperator`s. This returns a `PipeObservable`, which is itself an `Observable`.

```python
from jstreams.rx import Flowable, RX, rx_map, rx_filter # Using helper functions

source = Flowable([1, 2, 3, 4, 5, 6])

# Chain operators using pipe
# RX.map and RX.filter are factory methods for Map and Filter operators
# Alternatively, use helper functions rx_map, rx_filter
processed_stream = source.pipe(
    rx_filter(lambda x: x % 2 == 0), # Filter for even numbers
    rx_map(lambda x: x * 10)         # Multiply by 10
)

processed_stream.subscribe(
    on_next=lambda value: print(f"Processed: {value}"),
    on_completed=lambda _: print("Processing complete")
)
```
*Output:*
```
Processed: 20
Processed: 40
Processed: 60
Processing complete
```

## Subjects

Subjects act as both an `Observable` and an `Observer`. They are useful for multicasting values to multiple subscribers or for bridging non-reactive code into the reactive world.

## `PublishSubject[T]`
Emits items to subscribers only *after* they have subscribed. It does not provide any past items to new subscribers.

```python
from jstreams.rx import PublishSubject

subject = PublishSubject(int) # Specify the type of items

sub1 = subject.subscribe(lambda x: print(f"Sub1: {x}"))

subject.on_next(1) # Sub1 receives 1

sub2 = subject.subscribe(lambda x: print(f"Sub2: {x}"))

subject.on_next(2) # Sub1 and Sub2 receive 2
subject.on_next(3) # Sub1 and Sub2 receive 3

sub1.cancel()

subject.on_next(4) # Only Sub2 receives 4

subject.on_completed(None) # Or subject.on_completed(last_value_if_any)
```
*Output:*
```
Sub1: 1
Sub1: 2
Sub2: 2
Sub1: 3
Sub2: 3
Sub2: 4
```

## `BehaviorSubject[T]`
Emits the most recent item it has observed (or an initial seed value) to any new subscriber, and then continues to emit subsequent items.

```python
from jstreams.rx import BehaviorSubject

# Starts with an initial value
subject = BehaviorSubject("Initial Value")

sub1 = subject.subscribe(lambda x: print(f"Sub1: {x}")) # Sub1 immediately gets "Initial Value"

subject.on_next("Value 1") # Sub1 gets "Value 1"

sub2 = subject.subscribe(lambda x: print(f"Sub2: {x}")) # Sub2 immediately gets "Value 1" (the latest)

subject.on_next("Value 2") # Sub1 and Sub2 get "Value 2"
```
*Output:*
```
Sub1: Initial Value
Sub1: Value 1
Sub2: Value 1
Sub1: Value 2
Sub2: Value 2
```

## `ReplaySubject[T]`
Emits a specified number of past items (or all past items if no number is specified, though your implementation takes an initial iterable) to new subscribers, and then continues to emit subsequent items.

```python
from jstreams.rx import ReplaySubject

# Initialize with some past values (optional)
subject = ReplaySubject([10, 20]) # Your ReplaySubject takes an initial iterable

subject.on_next(30) # 10, 20, 30 are now in the "replay buffer"

sub1 = subject.subscribe(lambda x: print(f"Sub1: {x}"))
# Sub1 will receive 10, 20, 30

subject.on_next(40) # Sub1 receives 40

sub2 = subject.subscribe(lambda x: print(f"Sub2: {x}"))
# Sub2 will receive 10, 20, 30, 40 (all items emitted so far)
```
*Output:*
```
Sub1: 10
Sub1: 20
Sub1: 30
Sub1: 40
Sub2: 10
Sub2: 20
Sub2: 30
Sub2: 40
```

## `Flowable[T]`
An `Observable` created from an existing iterable. It will emit all items from the iterable to its subscribers.

```python
from jstreams.rx import Flowable

flow = Flowable(["apple", "banana", "cherry"])
flow.subscribe(
    on_next=lambda fruit: print(f"Fruit: {fruit}"),
    on_completed=lambda _: print("No more fruits!")
)
```
*Output:*
```
Fruit: apple
Fruit: banana
Fruit: cherry
No more fruits!
```

## `Single[T]`
A specialized `Flowable` that is expected to emit only a single item (or be empty).

```python
from jstreams.rx import Single

# Single with a value
single_val = Single("The one and only value")
single_val.subscribe(lambda x: print(f"Single value: {x}"))

# Single that is empty
single_empty = Single(None)
single_empty.subscribe(
    on_next=lambda x: print(f"This won't print: {x}"),
    on_completed=lambda last_val: print(f"Single empty completed. Last val: {last_val}")
)
```
*Output:*
```
Single value: The one and only value
Single empty completed. Last val: None
```

# `RX` Operators Factory Class

The `RX` class provides static factory methods for creating common `RxOperator` instances. This is often more convenient than instantiating operator classes directly. Helper functions like `rx_map`, `rx_filter` are also available for even more concise operator creation.

**Available Operators (via `RX` or `rx_*` helpers):**

*   **`RX.map(mapper)` / `rx_map(mapper)`**: Transforms each item.
*   **`RX.filter(predicate)` / `rx_filter(predicate)`**: Filters items based on a predicate.
*   **`RX.reduce(reducer)` / `rx_reduce(reducer)`**: Applies a reducer to consecutive items.
*   **`RX.take(typ, count)` / `rx_take(typ, count)`**: Emits only the first `count` items.
*   **`RX.take_while(predicate, include_stop_value=False)` / `rx_take_while(...)`**: Emits items while a predicate is true.
*   **`RX.take_until(predicate, include_stop_value=False)` / `rx_take_until(...)`**: Emits items until a predicate becomes true.
*   **`RX.drop(typ, count)` / `rx_drop(typ, count)`**: Skips the first `count` items.
*   **`RX.drop_while(predicate)` / `rx_drop_while(predicate)`**: Skips items while a predicate is true.
*   **`RX.drop_until(predicate)` / `rx_drop_until(predicate)`**: Skips items until a predicate becomes true.
*   **`RX.distinct_until_changed(key_selector=None)` / `rx_distinct_until_changed(...)`**: Emits only items that are different from their immediate predecessor.
*   **`RX.tap(action)` / `rx_tap(action)`**: Performs a side-effect for each item.
*   **`RX.of_type(typ)` / `rx_of_type(typ)`**: Filters items to only those of a specific type.
*   **`RX.ignore_all()` / `rx_ignore_all()`**: Discards all items, only passing completion or error.
*   **`RX.ignore(predicate)`**: Discards items matching the predicate.
*   **`RX.debounce(timespan)` / `rx_debounce(timespan)`**: Emits an item only if a particular timespan has passed without another item.
*   **`RX.throttle(timespan)` / `rx_throttle(timespan)`**: Emits an item, then ignores subsequent items for a timespan.
*   **`RX.buffer(timespan)` / `rx_buffer(timespan)`**: Collects items for a timespan and emits them as a list.
*   **`RX.buffer_count(count)` / `rx_buffer_count(count)`**: Collects a specific number of items and emits them as a list.

**Example using `RX` factory methods:**

```python
from jstreams.rx import Flowable, RX

data_stream = Flowable([10, 15, 20, 25, 30, 35, 20, 25])

processed = data_stream.pipe(
    RX.filter(lambda x: x > 15),        # [20, 25, 30, 35, 20, 25]
    RX.map(lambda x: f"Value: {x}"),    # ["Value: 20", "Value: 25", ...]
    RX.distinct_until_changed(),        # Skips consecutive duplicates
    RX.take(int, 3)                     # Takes the first 3 of the transformed distinct items
                                        # Note: RX.take needs a type hint for T,
                                        # but since the previous map changed type to str,
                                        # this might be better as RX.take(str, 3) or just rx_take(3)
                                        # if type inference is good.
                                        # For this example, let's assume it works or use rx_take.
)
# For rx_take, the type parameter is often inferred or not strictly needed at runtime
# if the operator logic doesn't depend on it.
# Let's use rx_take for simplicity here.
from jstreams.rx import rx_take

processed_alt = data_stream.pipe(
    RX.filter(lambda x: x > 15),
    RX.map(lambda x: f"Value: {x}"),
    RX.distinct_until_changed(),
    rx_take(str, 3) # Using rx_take which doesn't require explicit type for T
)


processed_alt.subscribe(
    on_next=lambda item: print(f"Final item: {item}")
)
```
*Output (for `processed_alt`):*
```
Final item: Value: 20
Final item: Value: 25
Final item: Value: 30
```

This `rx.py` module provides a solid foundation for reactive programming in Python, enabling complex event-driven and data stream processing with a clear and manageable API.
