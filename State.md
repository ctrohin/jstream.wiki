# State Management

This module provides utilities for managing global states within an application. It allows components to share and react to state changes, with support for both synchronous and asynchronous notifications.

## Public Functions

---

### `default_state(typ: type[T], value: Optional[T] = None) -> Optional[T]`

Returns a default value, typically used as a placeholder or initial value.

**Description:**
This function is intended to return a default value for a given type. In its current implementation, it simply returns the `value` passed to it. The `typ` argument is available for type hinting or future extensions but is not actively used by the function's logic (as indicated by `pylint: disable=unused-argument` in the source).

**Parameters:**
- `typ (type[T])`: The type for which a default value is desired (e.g., `int`, `str`).
- `value (Optional[T], optional)`: The specific value to be returned as the default. Defaults to `None`.

**Returns:**
- `Optional[T]`: The `value` that was passed in.

**Example:**
```python
from jstreams.state import default_state

# Example with an integer
int_val = default_state(int, 0)
print(f"Default int: {int_val}")
# Output: Default int: 0

# Example with a string
str_val = default_state(str, "initial")
print(f"Default str: {str_val}")
# Output: Default str: initial

# Example with no value provided (returns None)
none_val = default_state(bool)
print(f"Default with no value: {none_val}")
# Output: Default with no value: None
```

---

### `null_state(typ: type[T]) -> Optional[T]`

Returns a "null" state (typically `None`) for a given type.

**Description:**
This function is used to represent a state that is intentionally not set or is undefined. It's helpful in contexts where a type needs to be specified for a state variable, but the variable doesn't have a meaningful value yet. It internally calls `default_state(typ, None)`.

**Parameters:**
- `typ (type[T])`: The type of the state (e.g., `int`, `str`, `list`).

**Returns:**
- `Optional[T]`: Always returns `None`, representing the null state for the specified type.

**Example:**
```python
from jstreams.state import null_state

# Get a null state for an integer type
user_id_state = null_state(int)
if user_id_state is None:
    print("User ID is not set.")
# Output: User ID is not set.

# Example for a list type
# items_state = null_state(list)
# print(f"Items state: {items_state}")
# Output: Items state: None
```

---

### `use_state(key: str, default_value: T, on_change: Optional[Callable[[T, T], Any]] = None) -> tuple[Callable[[], T], Callable[[T], None]]`

Retrieves or creates a managed state, returning a getter and setter. `on_change` callbacks are executed synchronously.

**Description:**
This function is the primary way to interact with synchronously managed states. It provides a tuple containing a getter function (to read the state's current value) and a setter function (to update it). States are identified by a unique `key`. If a state with the given `key` already exists, it's returned; otherwise, a new state is created with `default_value`.

When the state's value is changed via the setter, any registered `on_change` callback is executed synchronously before the setter returns. The callback receives the new value and the old value as arguments.

**Parameters:**
- `key (str)`: A unique string identifier for the state.
- `default_value (T)`: The initial value for the state if it's being created for the first time. This is ignored if the state `key` already exists.
- `on_change (Optional[Callable[[T, T], Any]], optional)`: A callback function that is invoked synchronously when the state's value changes.
    - The first argument to the callback will be the new state value.
    - The second argument will be the old state value.
    - Defaults to `None` (no callback).

**Returns:**
- `tuple[Callable[[], T], Callable[[T], None]]`: A tuple `(getter, setter)`:
    - `getter()`: A function that takes no arguments and returns the current value of the state.
    - `setter(new_value: T)`: A function that takes the new value for the state and updates it.

**Example:**
```python
from jstreams.state import use_state

# Define a synchronous callback
def counter_changed(new_count, old_count):
    print(f"SYNC: Counter changed from {old_count} to {new_count}.")

# Initialize 'app_counter' state
get_app_counter, set_app_counter = use_state(
    key="app_counter",
    default_value=0,
    on_change=counter_changed
)

print(f"Initial counter: {get_app_counter()}")
# Output: Initial counter: 0

set_app_counter(1)
# Output: SYNC: Counter changed from 0 to 1.
print(f"Counter after first update: {get_app_counter()}")
# Output: Counter after first update: 1

set_app_counter(get_app_counter() + 5)
# Output: SYNC: Counter changed from 1 to 6.
print(f"Counter after second update: {get_app_counter()}")
# Output: Counter after second update: 6

# Another part of the code can access the same state
get_app_counter_elsewhere, _ = use_state("app_counter", 100) # default_value 100 is ignored
print(f"Counter accessed elsewhere: {get_app_counter_elsewhere()}")
# Output: Counter accessed elsewhere: 6
```

---

### `use_async_state(key: str, default_value: T, on_change: Optional[Callable[[T, T], Any]] = None) -> tuple[Callable[[], T], Callable[[T], None]]`

Retrieves or creates a managed state, returning a getter and setter. `on_change` callbacks are intended to be executed asynchronously.

**Description:**
This function is similar to `use_state` but is designed for scenarios where state change notifications should not block the main execution flow. The `on_change` callback, if provided, is intended to be executed in a separate thread. This is useful for I/O-bound operations or other tasks that might take time.

Like `use_state`, it uses a `key` to identify the state and a `default_value` for initialization.

**Parameters:**
- `key (str)`: A unique string identifier for the state.
- `default_value (T)`: The initial value for the state if it's being created for the first time. This is ignored if the state `key` already exists.
- `on_change (Optional[Callable[[T, T], Any]], optional)`: A callback function that is intended to be invoked asynchronously (in a new thread) when the state's value changes.
    - The first argument to the callback will be the new state value.
    - The second argument will be the old state value.
    - Defaults to `None` (no callback).

**Returns:**
- `tuple[Callable[[], T], Callable[[T], None]]`: A tuple `(getter, setter)`:
    - `getter()`: A function that takes no arguments and returns the current value of the state.
    - `setter(new_value: T)`: A function that takes the new value for the state and updates it.

**Example (Illustrates Intended Behavior):**
```python
import time
import threading
from jstreams.state import use_async_state # Assuming jstreams.state is in PYTHONPATH

# Define an asynchronous callback
def status_changed_async(new_status, old_status):
    current_thread_name = threading.current_thread().name
    print(f"[{current_thread_name}] ASYNC: Status changed from '{old_status}' to '{new_status}'. Processing...")
    time.sleep(0.5) # Simulate some work
    print(f"[{current_thread_name}] ASYNC: Processing for '{new_status}' complete.")

# Initialize 'system_status' state with an async callback
get_status, set_status = use_async_state(
    key="system_status",
    default_value="IDLE",
    on_change=status_changed_async
)

main_thread_name = threading.current_thread().name
print(f"[{main_thread_name}] Initial status: {get_status()}")

print(f"[{main_thread_name}] Setting status to 'PROCESSING'...")
set_status("PROCESSING") # Callback is intended to run in a new thread
print(f"[{main_thread_name}] Status immediately after set: {get_status()}") # Main thread continues

print(f"[{main_thread_name}] Setting status to 'COMPLETED'...")
set_status("COMPLETED") # Another callback is intended to run in a new thread
print(f"[{main_thread_name}] Status immediately after second set: {get_status()}")

print(f"[{main_thread_name}] Main thread doing other work...")
time.sleep(1.5) # Allow time for async tasks to complete
print(f"[{main_thread_name}] Main thread finished.")

# Expected output (order of ASYNC messages from different threads might vary, assuming correct implementation):
# [MainThread] Initial status: IDLE
# [MainThread] Setting status to 'PROCESSING'...
# [Thread-1 (or similar)] ASYNC: Status changed from 'IDLE' to 'PROCESSING'. Processing...
# [MainThread] Status immediately after set: PROCESSING
# [MainThread] Setting status to 'COMPLETED'...
# [Thread-2 (or similar)] ASYNC: Status changed from 'PROCESSING' to 'COMPLETED'. Processing...
# [MainThread] Status immediately after second set: COMPLETED
# [MainThread] Main thread doing other work...
# [Thread-1 (or similar)] ASYNC: Processing for 'PROCESSING' complete.
# [Thread-2 (or similar)] ASYNC: Processing for 'COMPLETED' complete.
# [MainThread] Main thread finished.
```