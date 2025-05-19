# scheduler.py - Task Scheduling

The `scheduler.py` module provides a simple yet effective way to schedule functions to run at specific intervals, at certain times of the day, or based on custom durations. It includes a `Duration` class for time calculations, a singleton scheduler, and convenient decorators for scheduling tasks.

# Core Concepts

*   **`_Scheduler`**: A singleton background thread that manages and executes scheduled jobs. It polls periodically to check if any jobs are due.
*   **`_Job`**: An internal representation of a task to be executed, including its function, period, and last run time.
*   **`Duration`**: A helper class to represent and manipulate time durations (days, hours, minutes).
*   **Decorators**: Python decorators (`@schedule_periodic`, `@schedule_daily`, `@schedule_hourly`, `@schedule_duration`) provide an easy way to mark functions for scheduling.

# `Duration` Class

Represents a duration of time and handles normalization (e.g., 70 minutes becomes 1 hour, 10 minutes).

*   **`Duration(days=0, hours=0, minutes=0)`**: Constructor.
*   **`to_seconds() -> int`**: Converts the duration to total seconds.
*   Supports `+` and `-` with other `Duration` objects (subtraction gives absolute difference).

```python
from jstreams.scheduler import Duration

d1 = Duration(minutes=70) # Becomes 1 hour, 10 minutes
print(f"d1: {d1._days}d, {d1._hours}h, {d1._minutes}m") # Accessing internal for demo
# Output: d1: 0d, 1h, 10m

d2 = Duration(hours=1)
d_sum = d1 + d2 # 2 hours, 10 minutes
print(f"Sum: {d_sum.to_seconds()} seconds") # Output: Sum: 7800 seconds

d3 = Duration(minutes=30)
d_diff = d1 - d3 # Difference is 40 minutes
print(f"Difference: {d_diff._minutes}m") # Output: Difference: 40m
```

# Scheduler Singleton and Configuration

The scheduler runs as a background thread. You interact with it primarily through the `scheduler()` function and decorators.

*   **`scheduler() -> _Scheduler`**: Returns the singleton scheduler instance.
*   **`scheduler().log_with(logger_fn)`**: Sets a custom logger for job errors.
*   **`scheduler().scan_modules(["your.module.tasks"])`**: Imports modules to discover decorated tasks.
*   **`scheduler().stop()`**: Stops the scheduler thread.
*   **`scheduler().reset()`**: Stops and resets the scheduler instance (useful for testing).
*   **Environment Variables**:
    *   `SCH_ENFORCE` (bool, default `True`): Enforces a minimum period (e.g., >10s) for periodic jobs.
    *   `SCH_POLLING` (int, default `10`): Polling interval in seconds.

```python
from jstreams.scheduler import scheduler, Duration
import logging
import time

# Example custom logger
def my_job_error_logger(exception: Exception):
    logging.error(f"Scheduler job failed: {exception}", exc_info=True)

# Configure the scheduler
sch = scheduler()
sch.log_with(my_job_error_logger)
# sch.enforce_minimum_period(False) # Optionally disable period enforcement
# sch.set_polling_period(5) # Check jobs every 5 seconds

# To discover decorated tasks in other files:
# sch.scan_modules(["my_project.scheduled_tasks"])

# Note: The scheduler starts automatically when the first job is added.
# To stop it (e.g., on application shutdown):
# sch.stop()
```

# Scheduling Functions

## Using Decorators (Recommended)

Decorators are the most straightforward way to schedule functions. The decorated function must be a static method or a standalone function.

## `@schedule_periodic(period, one_time=False, on_success=None, on_error=None)`
Runs a function every `period` seconds. If `one_time` is `True`, it runs only once after the initial `period`.

```python
from jstreams.scheduler import schedule_periodic, scheduler
import time

@schedule_periodic(period=3, one_time=True) # Runs once after 3 seconds
def my_one_time_task():
    print(f"One-time task executed at {time.ctime()}")

@schedule_periodic(period=5) # Runs every 5 seconds (ensure period > 10s if SCH_ENFORCE is True)
def my_repeating_task():
    print(f"Repeating task executed at {time.ctime()}")
    # Example of a task that might fail
    # if time.time() % 10 < 5:
    #     raise ValueError("Simulated task failure")

# To see these run, you'd need to keep the script alive, e.g.:
# scheduler() # Ensure scheduler is initialized if no jobs added yet
# print("Scheduler started. Waiting for tasks...")
# try:
#     while True:
#         time.sleep(1)
# except KeyboardInterrupt:
#     print("Stopping scheduler...")
#     scheduler().stop()
#     print("Scheduler stopped.")
```

## `@schedule_daily(hour, minute, on_success=None, on_error=None)`
Runs a function daily at the specified `hour` and `minute` (local time).

```python
from jstreams.scheduler import schedule_daily
import time

@schedule_daily(hour=10, minute=30) # Runs daily at 10:30 AM
def daily_report():
    print(f"Daily report generated at {time.ctime()}")

# daily_report() # You can still call it directly if needed
```

## `@schedule_hourly(minute, on_success=None, on_error=None)`
Runs a function hourly at the specified `minute` (local time).

```python
from jstreams.scheduler import schedule_hourly
import time

@schedule_hourly(minute=15) # Runs every hour at xx:15
def hourly_check():
    print(f"Hourly check performed at {time.ctime()}")
```

## `@schedule_duration(duration, on_success=None, on_error=None)`
Runs a function periodically based on a `Duration` object.

```python
from jstreams.scheduler import schedule_duration, Duration
import time

@schedule_duration(Duration(minutes=1, hours=0)) # Runs every 1 minute
def short_interval_task():
    print(f"Short interval task at {time.ctime()}")
```

## Programmatic Scheduling

You can also schedule functions directly using the scheduler instance.

```python
from jstreams.scheduler import scheduler, Duration
import time

def programmatic_task():
    print(f"Programmatic task executed at {time.ctime()}")

def success_callback(result):
    print(f"Programmatic task succeeded with result: {result}")

def error_callback(exception):
    print(f"Programmatic task failed: {exception}")

sch = scheduler()

# Schedule periodically
sch.schedule_periodic(
    programmatic_task,
    period=7, # e.g., every 7 seconds
    on_success=success_callback,
    on_error=error_callback
)

# Schedule daily
sch.schedule_daily(programmatic_task, hour=11, minute=00)

# Schedule hourly
sch.schedule_hourly(programmatic_task, minute=45)

# Schedule with Duration
sch.schedule_duration(programmatic_task, Duration(minutes=2))

# Schedule a one-time task
sch.schedule_periodic(programmatic_task, period=10, one_time=True)

# Keep alive to see tasks run (similar to decorator example)
# print("Programmatic tasks scheduled. Waiting...")
# try:
#     while True: time.sleep(1)
# except KeyboardInterrupt: sch.stop()
```

## Callbacks `on_success` and `on_error`

Both decorators and programmatic scheduling methods accept `on_success` and `on_error` callbacks:
*   `on_success(result: Any)`: Called if the scheduled function completes without raising an exception. It receives the return value of the function.
*   `on_error(exception: Exception)`: Called if the scheduled function raises an exception. It receives the exception instance.

These callbacks are executed in the same background thread as the job itself.

This module provides a flexible way to manage recurring or delayed tasks within your Python application. Remember to handle application shutdown gracefully by calling `scheduler().stop()`.