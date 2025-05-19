# Event Broadcasting and Management

The `eventing.py` module provides a simple publish-subscribe (pub-sub) mechanism for broadcasting events within your application. It allows different parts of your code to communicate by publishing events to specific channels (identified by event type and name) and subscribing to receive those events. It also includes decorators to simplify event listener registration and management on class instances.

# Core Concepts

*   **Event Channel (`_Event`)**: A stream for a specific type of event, optionally identified by a name. You get or create these channels using the `event()` function.
*   **Event Publisher**: Code that calls the `.publish()` method on an `_Event` channel to send an event.
*   **Event Subscriber**: Code that calls the `.subscribe()` method on an `_Event` channel to receive events. Subscribers provide a callback function (`on_publish`).
*   **Subscription (`EventSubscription`)**: An object returned by `.subscribe()` that represents an active subscription. It allows controlling the subscription (pause, resume, cancel).
*   **Event Broadcaster (`EventBroadcaster`)**: A singleton registry that holds all the event channels. Accessed via the `events()` function.
*   **Managed Events (`@managed_events`, `@on_event`)**: Decorators that automate the process of subscribing methods on a class instance to events and managing their subscriptions (especially cleanup).

# Public API

## Class `EventSubscription[T]`

Represents an active subscription to an event channel. It allows you to control the lifecycle and state of the subscription.

*   **`pause() -> None`**:
    Pause the subscription. While paused, the subscription will not receive any incoming events.
    ```python
    from jstreams.eventing import event

    my_event = event(str)
    sub = my_event.subscribe(lambda s: print(f"Received: {s}"))

    my_event.publish("Message 1") # Received: Message 1
    sub.pause()
    print("Subscription paused.")
    my_event.publish("Message 2") # This message is NOT received by the paused subscription
    ```

*   **`resume() -> None`**:
    Resume the subscription. When resumed, the subscription will start receiving upcoming events. Note that events published while the subscription was paused are typically lost (unless the underlying subject buffers, which `SingleValueSubject` does not for past events).
    ```python
    from jstreams.eventing import event

    my_event = event(str)
    sub = my_event.subscribe(lambda s: print(f"Received: {s}"))

    sub.pause()
    print("Subscription paused.")
    my_event.publish("Message 1 (while paused)")
    sub.resume()
    print("Subscription resumed.")
    my_event.publish("Message 2 (after resuming)") # Received: Message 2 (after resuming)
    ```

*   **`cancel() -> None`**:
    Cancel the subscription. Once canceled, the subscription will no longer receive events. This is the primary way to clean up a subscription when it's no longer needed.
    ```python
    from jstreams.eventing import event

    my_event = event(str)
    sub = my_event.subscribe(lambda s: print(f"Received: {s}"))

    my_event.publish("Message 1") # Received: Message 1
    sub.cancel()
    print("Subscription canceled.")
    my_event.publish("Message 2") # This message is NOT received
    ```

*   **`is_paused() -> bool`**:
    Checks if the subscription is currently paused.
    ```python
    from jstreams.eventing import event

    my_event = event(str)
    sub = my_event.subscribe(lambda s: print(f"Received: {s}"))

    print(f"Is paused initially: {sub.is_paused()}") # Output: Is paused initially: False
    sub.pause()
    print(f"Is paused after pause(): {sub.is_paused()}") # Output: Is paused after pause(): True
    sub.resume()
    print(f"Is paused after resume(): {sub.is_paused()}") # Output: Is paused after resume(): False
    ```

## Class `EventBroadcaster`

The public interface for accessing and managing event channels globally. You get the singleton instance using the `events()` function.

*   **`clear_event(event_type: type) -> EventBroadcaster`**:
    Clears all event channels associated with a specific event type, regardless of their names. This disposes all subscriptions on those channels.
    ```python
    from jstreams.eventing import events, event

    event(str, "channel1") # Create a string event channel
    event(str, "channel2") # Create another string event channel
    event(int) # Create an integer event channel

    print(f"Event types before clear: {events().get_event_types()}") # Output: Event types before clear: [<class 'str'>, <class 'int'>]
    events().clear_event(str)
    print(f"Event types after clearing str: {events().get_event_types()}") # Output: Event types after clearing str: [<class 'int'>]
    ```

*   **`clear() -> EventBroadcaster`**:
    Clears all event channels managed by the broadcaster. This disposes all subscriptions on all channels.
    ```python
    from jstreams.eventing import events, event

    event(str)
    event(int)
    print(f"Event types before clear all: {events().get_event_types()}") # Output: Event types before clear all: [<class 'str'>, <class 'int'>]
    events().clear()
    print(f"Event types after clear all: {events().get_event_types()}") # Output: Event types after clear all: []
    ```

*   **`has_event(event_type: type, event_name: str = "__default__") -> bool`**:
    Checks if an event channel for the given type and name exists in the broadcaster.
    ```python
    from jstreams.eventing import events, event

    event(str, "my_named_event") # Create it

    print(f"Has str default event: {events().has_event(str)}") # Output: Has str default event: False
    print(f"Has str 'my_named_event': {events().has_event(str, 'my_named_event')}") # Output: Has str 'my_named_event': True
    print(f"Has int default event: {events().has_event(int)}") # Output: Has int default event: False
    ```

*   **`get_event_types() -> list[type]`**:
    Returns a list of all event types for which at least one channel exists.
    ```python
    from jstreams.eventing import events, event

    event(str, "channel1")
    event(str, "channel2")
    event(int)
    event(float)

    # Note: Order might vary depending on Python version and insertion order
    print(f"All event types: {events().get_event_types()}") # Output: All event types: [<class 'str'>, <class 'int'>, <class 'float'>]
    ```

## Function `events() -> EventBroadcaster`

Returns the singleton instance of the `EventBroadcaster`. This is the main entry point to interact with the event system globally.

*   **Returns**: The singleton `EventBroadcaster` instance.
    ```python
    from jstreams.eventing import events

    broadcaster = events()
    # Use broadcaster methods like .get_event(), .clear(), etc.
    ```

## Function `event(event_type: type[T], event_name: str = "__default__") -> _Event[T]`

Retrieves or creates a specific event channel based on type and name. This function acts as the main entry point for accessing event streams. It returns an `_Event` object which allows publishing events of the specified `event_type` and subscribing to receive them.

If an event channel for the given `event_type` and `event_name` does not exist, it will be created automatically. Subsequent calls with the same type and name will return the *same* channel instance.

*   **`event_type (type[T])`**: The class/type of the event objects (e.g., `str`, `int`, a custom data class).
*   **`event_name (str, optional)`**: A name to distinguish channels of the same type. Defaults to `__DEFAULT_EVENT_NAME__` ("__default__").
*   **Returns**: An `_Event[T]` object representing the specific event channel.

```python
from jstreams.eventing import event

# Get the default event channel for strings
string_channel = event(str)

# Get a named event channel for integers
counter_channel = event(int, event_name="counter")

# These are the same channel instance
same_string_channel = event(str)
print(f"Are channels the same? {string_channel is same_string_channel}") # Output: Are channels the same? True

# These are different channel instances
different_channel = event(str, event_name="another_name")
print(f"Are channels different? {string_channel is different_channel}") # Output: Are channels different? False
```

## Function `on_event(event_type: type, event_name: str = "__default__") -> Callable[[Callable[..., Any]], Callable[..., Any]]`

Method decorator to mark a method as a listener for a specific event. This decorator is intended to be used on methods within a class that is also decorated with `@managed_events`.

When the `@managed_events` class is instantiated, it will find all methods decorated with `@on_event` and automatically subscribe them to the specified event channels. The decorated method will be called with the event payload as its single argument (after `self`).

*   **`event_type (type)`**: The type of the event to listen for.
*   **`event_name (str, optional)`**: The specific name of the event channel. Defaults to `__DEFAULT_EVENT_NAME__`.
*   **Returns**: The decorator function.

```python
from jstreams.eventing import managed_events, on_event, event

# Assume a simple event type
class UserLoggedIn:
    def __init__(self, username):
        self.username = username

@managed_events() # This class will have its event listeners managed
class UserActivityMonitor:
    def __init__(self, monitor_name):
        self.name = monitor_name
        print(f"Monitor '{self.name}' initialized.")
        # Subscriptions for @on_event methods are set up automatically here by @managed_events

    @on_event(UserLoggedIn) # Listen to UserLoggedIn events (default name)
    def handle_user_login(self, event_payload: UserLoggedIn):
        print(f"[{self.name}] User logged in: {event_payload.username}")

    @on_event(str, event_name="app_status") # Listen to string events on the "app_status" channel
    def handle_app_status(self, status_message: str):
        print(f"[{self.name}] App status update: {status_message}")

# Get the event channels
user_login_channel = event(UserLoggedIn)
app_status_channel = event(str, event_name="app_status")

# Create an instance of the managed class
monitor = UserActivityMonitor("MainMonitor")

# Publish events
user_login_channel.publish(UserLoggedIn("Alice"))
app_status_channel.publish("System OK")

# When the monitor instance is no longer needed, dispose its subscriptions
# monitor.dispose_managed_events() # Explicit call
# Or use a 'with' statement (see @managed_events docs)
```

## Function `managed_events() -> Callable[[ClsT], ClsT]`

Class decorator that automatically subscribes methods marked with `@on_event` to their respective events and manages their subscriptions.

It modifies the class's `__init__` method to set up subscriptions after the instance is initialized. Subscriptions are made for `@on_event` decorated methods found in the class itself and its base classes.

A `dispose_managed_events()` method is added to the class for explicit cleanup of all subscriptions made through this mechanism for an instance.

The decorated class also becomes a context manager, so using an instance in a `with` statement will automatically call `dispose_managed_events()` on exit.

*   **Returns**: The class decorator function.

```python
from jstreams.eventing import managed_events, on_event, event

class DataUpdated:
    def __init__(self, data):
        self.data = data

@managed_events()
class DataProcessor:
    def __init__(self, processor_id):
        self.id = processor_id
        print(f"Processor {self.id} initialized.")
        # Subscriptions are set up here by the decorator

    @on_event(DataUpdated)
    def process_update(self, update: DataUpdated):
        print(f"Processor {self.id} processing data: {update.data}")

    @on_event(str, event_name="control")
    def handle_control_signal(self, signal: str):
        print(f"Processor {self.id} received control signal: {signal}")
        if signal == "stop":
            print(f"Processor {self.id} stopping...")
            # You might dispose subscriptions here, or rely on the context manager
            # self.dispose_managed_events()

# Get event channels
data_channel = event(DataUpdated)
control_channel = event(str, event_name="control")

# Use the managed class instance within a context manager
with DataProcessor("A") as processor_a:
    print("Entering processor A context.")
    data_channel.publish(DataUpdated([1, 2]))
    control_channel.publish("status")

    # When exiting the 'with' block, processor_a.dispose_managed_events() is called automatically.
print("Exited processor A context.")

# Create another instance outside a context manager and manage manually
processor_b = DataProcessor("B")
data_channel.publish(DataUpdated([3, 4]))
control_channel.publish("status")
processor_b.dispose_managed_events() # Explicit cleanup
print("Processor B disposed manually.")

# Events published after disposal are not received
data_channel.publish(DataUpdated([5, 6]))
```

## Function `dispose_managed_events_from(obj: Any) -> None`

A helper function to explicitly dispose of managed event subscriptions on an object, if that object is an instance of a class decorated with `@managed_events`. It safely checks if the object has the `dispose_managed_events` method and calls it.

*   **`obj (Any)`**: The object whose managed event subscriptions should be disposed.
    ```python
    from jstreams.eventing import managed_events, on_event, dispose_managed_events_from, event

    @managed_events()
    class CleanupExample:
        @on_event(str)
        def handle_string(self, s: str):
            print(f"CleanupExample received: {s}")

    example_instance = CleanupExample()
    string_event = event(str)

    string_event.publish("Hello before cleanup") # Output: CleanupExample received: Hello before cleanup
    dispose_managed_events_from(example_instance) # Dispose subscriptions
    print("Managed events disposed.")
    string_event.publish("Hello after cleanup") # No output from CleanupExample
    ```

## Function `wait_for_event(event_type: type[T], event_name: str = "__default__", timeout: Optional[float] = None, condition: Optional[Callable[[T], bool]] = None) -> Opt[T]`

Waits for the next event of a specific type and name to be published. It can optionally wait for an event that satisfies a given condition and/or time out after a specified duration.

This function is blocking and intended for scenarios where you need to wait for a specific event before proceeding. It uses a temporary subscription which is automatically canceled once an event is received (and matches the condition) or the timeout occurs.

*   **`event_type (type[T])`**: The type of the event to wait for.
*   **`event_name (str, optional)`**: The specific name of the event channel. Defaults to `__DEFAULT_EVENT_NAME__`.
*   **`timeout (Optional[float], optional)`**: The maximum number of seconds to wait. If `None`, waits indefinitely. Defaults to `None`.
*   **`condition (Optional[Callable[[T], bool]], optional)`**: An optional function that the event payload must satisfy. If provided, only events for which `condition(payload)` returns `True` will unblock the wait. Defaults to `None`.
*   **Returns**: An `Opt[T]` containing the event payload if an event was received and matched the condition within the timeout, otherwise an empty `Opt`.

```python
from jstreams.eventing import event, wait_for_event
import time
import threading

# Get the event channel
status_event = event(str, event_name="status_updates")

# Simulate publishing an event after a delay
def publish_later():
    time.sleep(0.1) # Wait a bit
    status_event.publish("System Ready")
    time.sleep(0.1)
    status_event.publish("Processing Data")
    time.sleep(0.1)
    status_event.publish("Processing Complete")

threading.Thread(target=publish_later).start()

print("Waiting for 'System Ready' status...")
# Wait for the specific event payload "System Ready"
ready_opt = wait_for_event(str, event_name="status_updates", condition=lambda s: s == "System Ready", timeout=1.0)

if ready_opt.is_present():
    print(f"Received expected status: {ready_opt.get()}")
else:
    print("Timeout or unexpected status received.")

# Example of waiting with a timeout for an event that might not happen
print("\nWaiting for 'Critical Error' status with timeout...")
error_opt = wait_for_event(str, event_name="status_updates", condition=lambda s: s == "Critical Error", timeout=0.5)

if error_opt.is_present():
    print(f"Received critical error: {error_opt.get()}")
else:
    print("Timeout occurred while waiting for critical error.")
```