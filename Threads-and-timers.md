# Threading and Scheduling Utilities

This document describes the public API for the threading and scheduling utilities found in `/home/cristi/jstream/jstreams/thread.py` and `/home/cristi/jstream/jstreams/timer.py`. These modules provide base classes for creating cancellable looping threads and functions for scheduling one-time or recurring tasks with simple timer and interval mechanisms.

# Threading Utilities (`/home/cristi/jstream/jstreams/thread.py`)

This module provides abstract base classes for creating threads that run a loop and can be cancelled gracefully.

## Protocol `Cancellable`

A simple protocol defining a `cancel()` method. This is used to type-hint objects that can be requested to stop their operation.

*   **`cancel(self) -> None`**:
    Requests the object to stop its ongoing operation. Implementations should handle this request gracefully, typically by setting an internal flag that the main loop checks.

```python
from jstreams.thread import Cancellable
import time

class MyCancellableTask(Cancellable):
    def __init__(self):
        self._running = True

    def run(self):
        print("Task started...")
        while self._running:
            print("Task is running...")
            time.sleep(0.5)
        print("Task cancelled.")

    def cancel(self) -> None:
        self._running = False

task = MyCancellableTask()
# In a real scenario, you'd run this in a thread:
# import threading
# t = threading.Thread(target=task.run)
# t.start()
# time.sleep(1.2)
# task.cancel()
# t.join()
```

## Class `LoopingThread`

An abstract base class for creating threads that execute a `loop()` method repeatedly until cancelled. It inherits from `threading.Thread` and implements the `Cancellable` protocol.

*   **`__init__(self) -> None`**:
    Initializes the `LoopingThread`. Sets up the internal running flag. You should call `super().__init__()` in subclasses.
*   **`loop(self) -> None`**:
    An abstract method that must be implemented by subclasses. This method contains the code that will be executed repeatedly in the thread's main loop. **Important**: This method should include its own sleeping or blocking logic to avoid consuming 100% CPU.
*   **`cancel(self) -> None`**:
    Requests the thread to stop its loop. Sets an internal flag. The thread will stop after completing its current `loop()` iteration and checking the flag.
*   **`run(self) -> None`**:
    The main entry point for the thread when `start()` is called. It repeatedly calls `self.loop()` as long as the internal running flag is `True`. You typically do not override this method.
*   **`is_running(self) -> bool`**:
    Checks if the thread is currently marked as running.

```python
from jstreams.thread import LoopingThread
import time

class MyPollingThread(LoopingThread):
    def __init__(self, interval: float):
        super().__init__()
        self._interval = interval
        print("Polling thread initialized.")

    def loop(self) -> None:
        """This method runs repeatedly."""
        print(f"Polling at {time.ctime()}...")
        # Include sleep here to control the loop frequency
        time.sleep(self._interval)

# Example Usage (requires running in a separate script or interactive session)
# poller = MyPollingThread(interval=2)
# print("Starting poller...")
# poller.start() # Starts the thread, which calls run(), which calls loop() repeatedly
#
# # Let it run for a bit
# time.sleep(5)
#
# print("Requesting poller cancel...")
# poller.cancel() # Request cancellation
# poller.join() # Wait for the thread to finish its current loop and exit
# print("Poller stopped.")
```

## Class `CallbackLoopingThread`

An extension of `LoopingThread` that takes a callback function in its constructor. This callback function is then executed repeatedly in the `loop()`. This simplifies creating looping threads when the loop logic is just a single function call.

*   **`__init__(self, callback: Callable[[], Any]) -> None`**:
    Initializes the `CallbackLoopingThread`.
    *   `callback (Callable[[], Any])`: The function to be called repeatedly in the loop. **Important**: This callback function must include its own sleeping or blocking logic.
*   **`loop(self) -> None`**:
    Implements the abstract method from `LoopingThread`. It simply calls the provided `callback`.

```python
from jstreams.thread import CallbackLoopingThread
import time

def my_callback_task():
    """This function will be called repeatedly."""
    print(f"Callback task running at {time.ctime()}...")
    # The callback MUST include sleep or blocking
    time.sleep(1.5)

# Example Usage (requires running in a separate script or interactive session)
# callback_thread = CallbackLoopingThread(my_callback_task)
# print("Starting callback thread...")
# callback_thread.start()
#
# time.sleep(4)
#
# print("Requesting callback thread cancel...")
# callback_thread.cancel()
# callback_thread.join()
# print("Callback thread stopped.")
```

## Function `cancel_thread(thread: Cancellable) -> None`

A convenience function to call the `cancel()` method on any object that implements the `Cancellable` protocol.

*   **`thread (Cancellable)`**: The object to cancel.

```python
from jstreams.thread import cancel_thread, LoopingThread
import time

class SimpleLoop(LoopingThread):
    def loop(self):
        print("Simple loop...")
        time.sleep(0.2)

# Example Usage
# loop_thread = SimpleLoop()
# loop_thread.start()
# time.sleep(0.5)
# print("Cancelling via helper...")
# cancel_thread(loop_thread) # Uses the helper function
# loop_thread.join()
# print("Helper cancellation complete.")
```

# Scheduling Utilities (`/home/cristi/jstream/jstreams/timer.py`)

This module provides simple timer and interval functions using background threads.

## Class `Timer`

A thread-based timer that executes a callback function once after a specified delay. It can be cancelled before the delay elapses.

*   **`__init__(self, time: float, cancel_polling_time: float, callback: Callable[[], Any]) -> None`**:
    Initializes the `Timer`.
    *   `time (float)`: The total delay in seconds before the callback should be executed. Must be > 0.
    *   `cancel_polling_time (float)`: The interval in seconds at which the timer thread checks if it has been cancelled. Must be > 0 and less than `time`.
    *   `callback (Callable[[], Any])`: The function to execute after the delay.
    *   **Raises**: `ValueError` if `time` or `cancel_polling_time` are invalid.
*   **`cancel(self) -> None`**:
    Cancels the timer. If called before the `time` elapses, the callback will not be executed.
*   **`run(self) -> None`**:
    The main entry point for the thread. Waits for the specified `time` while periodically checking the cancel flag, then executes the callback if not cancelled. You typically do not override this.

```python
from jstreams.timer import Timer
import time

def delayed_action():
    print(f"Delayed action executed at {time.ctime()}")

# Example 1: Timer that runs
# timer1 = Timer(time=1.5, cancel_polling_time=0.1, callback=delayed_action)
# print("Starting timer 1...")
# timer1.start()
# timer1.join() # Wait for it to finish
# Output (after 1.5 seconds): Delayed action executed at ...

# Example 2: Timer that is cancelled
# timer2 = Timer(time=3, cancel_polling_time=0.1, callback=delayed_action)
# print("Starting timer 2...")
# timer2.start()
# time.sleep(0.5)
# print("Cancelling timer 2...")
# timer2.cancel()
# timer2.join() # Wait for it to finish (which should be quick after cancel)
# Output: (No "Delayed action executed" message)
```

## Class `Interval`

A thread-based timer that repeatedly executes a callback function at a fixed interval until cancelled. It inherits from `LoopingThread`.

*   **`__init__(self, interval: float, callback: Callable[[], Any]) -> None`**:
    Initializes the `Interval`.
    *   `interval (float)`: The time in seconds between consecutive executions of the callback. Must be > 0.
    *   `callback (Callable[[], Any])`: The function to execute repeatedly.
    *   **Raises**: `ValueError` if `interval` is invalid.
*   **`loop(self) -> None`**:
    Implements the abstract method from `LoopingThread`. It sleeps for the specified `interval` and then calls the `callback`.
*   **`cancel(self) -> None`**:
    Inherited from `LoopingThread`. Requests the thread to stop its loop.

```python
from jstreams.timer import Interval
import time

def repeated_action():
    print(f"Repeated action at {time.ctime()}")

# Example Usage (requires running in a separate script or interactive session)
# interval_timer = Interval(interval=1.0, callback=repeated_action)
# print("Starting interval timer...")
# interval_timer.start()
#
# time.sleep(3.5) # Let it run a few times
#
# print("Cancelling interval timer...")
# interval_timer.cancel()
# interval_timer.join()
# print("Interval timer stopped.")
# Output: Repeated action messages every ~1 second for 3 seconds.
```

## Class `CountdownTimer`

A thread-based timer that executes a callback function once after a specified delay. Unlike `Timer`, it does *not* support cancellation. It's a fire-and-forget mechanism.

*   **`__init__(self, timeout: float, callback: Callable[[], Any]) -> None`**:
    Initializes the `CountdownTimer`.
    *   `timeout (float)`: The total delay in seconds before the callback should be executed. Must be > 0.
    *   `callback (Callable[[], Any])`: The function to execute after the delay.
    *   **Raises**: `ValueError` if `timeout` is invalid.
*   **`run(self) -> None`**:
    The main entry point for the thread. Sleeps for the specified `timeout` and then executes the callback. You cannot cancel this process once `start()` is called.

```python
from jstreams.timer import CountdownTimer
import time

def fire_and_forget_action():
    print(f"Fire-and-forget action executed at {time.ctime()}")

# Example Usage
# countdown = CountdownTimer(timeout=1.0, callback=fire_and_forget_action)
# print("Starting countdown timer...")
# countdown.start()
# countdown.join() # Wait for it to finish
# Output (after 1 second): Fire-and-forget action executed at ...
```

## Function `set_timer(timeout: float, callback: Callable[[], Any]) -> Cancellable`

A convenience function to create, start, and return a cancellable `Timer` instance. Uses a default `cancel_polling_time` of 1 second.

*   **`timeout (float)`**: The delay in seconds. Must be > 0.
*   **`callback (Callable[[], Any])`**: The function to execute after the delay.
*   **Returns**: A `Cancellable` object (the `Timer` instance).

```python
from jstreams.timer import set_timer, clear # clear is also a helper
import time

def timer_helper_action():
    print(f"Timer helper action at {time.ctime()}")

# Example Usage
# timer_cancellable = set_timer(timeout=2.0, callback=timer_helper_action)
# print("Starting timer via helper...")
# time.sleep(0.5)
# print("Cancelling timer via helper...")
# clear(timer_cancellable) # Use the clear helper to cancel
# # The thread will finish shortly after cancellation
```

## Function `set_interval(interval: float, callback: Callable[[], Any]) -> Cancellable`

A convenience function to create, start, and return a cancellable `Interval` instance.

*   **`interval (float)`**: The time in seconds between callback executions. Must be > 0.
*   **`callback (Callable[[], Any])`**: The function to execute repeatedly.
*   **Returns**: A `Cancellable` object (the `Interval` instance).

```python
from jstreams.timer import set_interval, clear
import time

def interval_helper_action():
    print(f"Interval helper action at {time.ctime()}")

# Example Usage (requires running in a separate script or interactive session)
# interval_cancellable = set_interval(interval=0.8, callback=interval_helper_action)
# print("Starting interval via helper...")
#
# time.sleep(2.5) # Let it run a few times
#
# print("Cancelling interval via helper...")
# clear(interval_cancellable) # Use the clear helper to cancel
# interval_cancellable.join() # Wait for the thread to finish
# print("Interval helper stopped.")
```

## Function `clear(cancellable: Cancellable) -> None`

A convenience function to call the `cancel()` method on any object that implements the `Cancellable` protocol. Useful for stopping timers or intervals returned by `set_timer` or `set_interval`.

*   **`cancellable (Cancellable)`**: The object to cancel.

```python
# See examples for set_timer and set_interval above, which use the clear helper.
```

These modules provide fundamental building blocks for managing time-based and looping tasks in separate threads within your application. Remember that managing threads requires care, especially regarding shared resources and graceful shutdown.