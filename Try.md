# Try API - Robust and Fluent Error Handling
The `try_opt.py` module provides a powerful `Try` monad and utility functions for handling operations that might fail. It allows for elegant chaining of operations, error recovery, retries, and resource management, aiming to make error handling more declarative and less verbose.

# Core Concepts

*   **`Try[T]`**: A container that wraps a function call (an operation). It represents a computation that might succeed with a value of type `T` or fail with an exception.
*   **`Opt[T]`**: The result of executing a `Try` operation via its `get()` method is an `Opt[T]` (from `jstreams.stream.Opt`). `Opt` is similar to `Optional[T]` but provides a richer API for chaining operations on the contained value if present.
*   **Logging**: By default, exceptions caught by `Try` or utility functions are logged using a logger named `uncaught_exception_logger`. This can be configured via standard Python logging, or a custom logger can be provided to `Try` instances.

# Utility Functions

**`catch(fn, logger=None)`**

Executes a function `fn`, catches any `Exception`, logs it, and returns an `Optional` result.

*   **`fn: Callable[[], T]`**: The function to execute.
*   **`logger: Optional[ErrorLogger]`**: Optional logger.
*   **Returns**: `Optional[T]` (the result of `fn` or `None` on exception).

```python
from jstreams.try_opt import catch
import logging

# Configure a simple logger to see output
logging.basicConfig(level=logging.ERROR)
logger = logging.getLogger("my_app_logger") # Or use the default "uncaught_exception_logger"

def might_fail(succeed: bool) -> str:
    if succeed:
        return "Success!"
    raise ValueError("Something went wrong")

result_success = catch(lambda: might_fail(True), logger=logger)
print(f"Catch Success: {result_success}") # Output: Catch Success: Success!

result_failure = catch(lambda: might_fail(False), logger=logger)
# An error message "Uncaught exception" (or custom if logger configured differently) will be logged
print(f"Catch Failure: {result_failure}") # Output: Catch Failure: None
```

## `catch_with(with_val, fn, logger=None)`

Executes `fn(with_val)`, catches any `Exception`, logs it, and returns an `Optional` result.

*   **`with_val: K`**: The argument to pass to `fn`.
*   **`fn: Callable[[K], V]`**: The function to execute.
*   **`logger: Optional[ErrorLogger]`**: Optional logger.
*   **Returns**: `Optional[V]` (the result of `fn(with_val)` or `None` on exception).

```python
from jstreams.try_opt import catch_with

def process_value(val: int) -> str:
    if val > 0:
        return f"Processed: {val * 2}"
    raise TypeError("Invalid value for processing")

result_ok = catch_with(10, process_value)
print(f"Catch With OK: {result_ok}") # Output: Catch With OK: Processed: 20

result_err = catch_with(-5, process_value)
# An error message will be logged
print(f"Catch With Error: {result_err}") # Output: Catch With Error: None
```

## `raises(fn, exception_type)`

Checks if executing `fn` raises a specific `exception_type`.

*   **`fn: Callable[[], Any]`**: The function to execute.
*   **`exception_type: type[Exception]`**: The type of exception to check for.
*   **Returns**: `bool` (True if `fn` raises `exception_type`, False otherwise).

```python
from jstreams.try_opt import raises

def f1():
    raise ValueError("A value error")

def f2():
    return "No error"

print(f"f1 raises ValueError? {raises(f1, ValueError)}") # Output: f1 raises ValueError? True
print(f"f1 raises TypeError? {raises(f1, TypeError)}")   # Output: f1 raises TypeError? False
print(f"f2 raises ValueError? {raises(f2, ValueError)}") # Output: f2 raises ValueError? False
```

## `try_(fn)`

A factory function to create a `Try[T]` instance. This is the most common way to start a `Try` chain.

*   **`fn: Callable[[], T]`**: The function whose execution will be wrapped.
*   **Returns**: `Try[T]`.

```python
from jstreams.try_opt import try_

def get_data_from_network():
    # Simulate network call
    # raise TimeoutError("Network timeout")
    return {"data": "some content"}

attempt = try_(get_data_from_network)
# Now you can chain methods like .get(), .on_failure(), .retry(), etc.
# result_opt = attempt.get()
# print(f"try_ result: {result_opt.or_else(None)}")
```

## `try_with_resource(fn)`

Factory function to create a `Try[T]` for an operation that yields a context manager (a resource that needs to be closed, e.g., a file). `__enter__` and `__exit__` are handled automatically.

*   **`fn: Callable[[], T]`**: A function that returns a context manager.
*   **Returns**: `Try[T]`.

```python
from jstreams.try_opt import try_with_resource

class MyResource:
    def __init__(self, name):
        self.name = name
        print(f"Resource '{self.name}' acquiring.")
    def __enter__(self):
        print(f"Resource '{self.name}' entered.")
        # if self.name == "fail_enter": raise ValueError("Fail on enter")
        return self
    def process(self):
        print(f"Resource '{self.name}' processing.")
        if self.name == "fail_process": raise RuntimeError("Fail during process")
        return f"Processed {self.name}"
    def __exit__(self, exc_type, exc_val, exc_tb):
        print(f"Resource '{self.name}' exiting. Exception: {exc_type}")

# Successful resource usage
try_with_resource(lambda: MyResource("good_resource")) \
    .and_then(lambda res: res.process()) \
    .on_success(lambda result: print(f"Success with resource: {result}")) \
    .exec()
# Output:
# Resource 'good_resource' acquiring.
# Resource 'good_resource' entered.
# Resource 'good_resource' processing.
# Success with resource: Processed good_resource
# Resource 'good_resource' exiting. Exception: None

# Failing resource usage
try_with_resource(lambda: MyResource("fail_process")) \
    .and_then(lambda res: res.process()) \
    .on_failure(lambda e: print(f"Failure with resource: {e}")) \
    .exec()
# Output:
# Resource 'fail_process' acquiring.
# Resource 'fail_process' entered.
# Resource 'fail_process' processing.
# (Error log for RuntimeError: Fail during process)
# Failure with resource: Fail during process
# Resource 'fail_process' exiting. Exception: <class 'RuntimeError'>
```

## `try_of(value)`

Factory function to create a `Try[T]` from an existing value. The operation will fail (raise `ValueError` internally) if the provided value is `None`.

*   **`value: Optional[T]`**: The value to wrap.
*   **Returns**: `Try[T]`.

```python
from jstreams.try_opt import try_of

result_opt1 = try_of("Hello").get()
print(f"try_of with value: {result_opt1.get()}") # Output: try_of with value: Hello

result_opt2 = try_of(None).get()
# An error "None object provided" will be logged
print(f"try_of with None: {result_opt2.is_present()}") # Output: try_of with None: False
```

# Class `Try[T]`

The `Try` class is the core of the module. It wraps a callable and provides methods to define how to handle its success or failure.

## Creating a `Try` Instance

Usually done via factory functions: `try_(fn)`, `try_with_resource(fn)`, `try_of(value)`.

## Key Methods

## `.get() -> Opt[T]`

Executes the entire `Try` chain (initial operation, `and_then` steps, retries, recovery, `on_success`/`on_failure`/`and_finally` handlers).
Returns an `Opt[T]` containing the result if successful (or successfully recovered), or an empty `Opt` if it failed and couldn't recover.
**Important**: The `get()` method (or `exec()`) actually triggers the execution of the entire chain.

## `.exec() -> None`

Same as `.get()` but doesn't return the `Opt` result. Useful when you're only interested in side effects.

## `.with_logger(logger: ErrorLogger) -> Try[T]`
## `.with_error_message(error_message: str) -> Try[T]`
## `.on_failure_log(message: str, error_log: ErrorLogger) -> Try[T]`
## `.mute() -> Try[T]`

Configure logging for this `Try` instance. `mute()` suppresses logging by using a no-op logger.

```python
from jstreams.try_opt import try_
import logging

# Custom logger setup
my_logger = logging.getLogger("TryExampleLogger")
my_logger.setLevel(logging.INFO)
handler = logging.StreamHandler()
handler.setFormatter(logging.Formatter('%(name)s - %(levelname)s - %(message)s'))
my_logger.addHandler(handler)

def risky_operation():
    raise ConnectionError("Network is down")

try_(risky_operation) \
    .with_logger(my_logger) \
    .with_error_message("Failed to connect during risky_operation") \
    .exec()
# Output (logged by my_logger):
# TryExampleLogger - ERROR - Failed to connect during risky_operation
# Traceback (most recent call last):
#   ...
# ConnectionError: Network is down
```

## `.retry(retries: int, delay_between: float = 0.0) -> Try[T]`
## `.retry_if(predicate: Callable[[Exception], bool], retries: int, delay_between: float = 0.0) -> Try[T]`

Configure retry behavior. `retry` retries on any exception. `retry_if` retries only if the `predicate` returns `True` for the caught exception.

```python
from jstreams.try_opt import try_
import time

attempts_made = 0
def flaky_service():
    global attempts_made
    attempts_made += 1
    print(f"Attempt {attempts_made}...")
    if attempts_made < 3:
        raise InterruptedError("Service temporarily unavailable")
    return "Service responded!"

result = try_(flaky_service) \
    .retry_if(lambda e: isinstance(e, InterruptedError), retries=3, delay_between=0.1) \
    .get()

print(f"Flaky service result: {result.or_else('Failed after retries')}")
# Output:
# Attempt 1...
# (Error log for InterruptedError)
# Attempt 2...
# (Error log for InterruptedError)
# Attempt 3...
# Service responded!
```

## `.and_then(fn: Callable[[T], Any]) -> Try[T]`

If the preceding operation in the `Try` chain succeeds, its result is passed to `fn`. If `fn` raises an exception, the `Try` fails.

## `.on_success(fn: Callable[[Optional[T]], Any]) -> Try[T]`

Registers a callback `fn` to be executed if the entire `Try` chain (including all `and_then` steps) succeeds. `fn` receives the final successful result. Exceptions in `fn` are caught and logged.

## `.on_failure(fn: Callable[[Exception], Any]) -> Try[T]`

Registers a callback `fn` to be executed if the `Try` chain fails (after all retries). `fn` receives the exception that caused the failure. Multiple failure handlers can be added. Exceptions in handlers are caught and logged.

## `.and_finally(fn: Callable[[Optional[T]], Any]) -> Try[T]`

Registers a callback `fn` to be executed after the `Try` chain completes, regardless of success or failure. `fn` receives the successful result (if any), otherwise `None`. Multiple finally handlers can be added. Exceptions in handlers are caught and logged.

```python
from jstreams.try_opt import try_

def step1_success():
    print("Executing Step 1 (success)")
    return "Result from Step 1"

def step1_failure():
    print("Executing Step 1 (failure)")
    raise ValueError("Failure in Step 1")

def step2(data_from_step1: str):
    print(f"Executing Step 2 with: {data_from_step1}")
    return f"Processed: {data_from_step1}"

print("--- Example: Successful chain ---")
try_(step1_success) \
    .and_then(step2) \
    .on_success(lambda result: print(f"Overall Success: {result}")) \
    .on_failure(lambda exc: print(f"Overall Failure: {type(exc).__name__} - {exc}")) \
    .and_finally(lambda result_or_none: print(f"Finally block. Result was: {result_or_none}")) \
    .exec()
# Output:
# --- Example: Successful chain ---
# Executing Step 1 (success)
# Executing Step 2 with: Result from Step 1
# Overall Success: Processed: Result from Step 1
# Finally block. Result was: Processed: Result from Step 1

print("\n--- Example: Failing chain ---")
try_(step1_failure) \
    .and_then(step2) \
    .on_success(lambda result: print(f"Overall Success: {result}")) \
    .on_failure(lambda exc: print(f"Overall Failure: {type(exc).__name__} - {exc}")) \
    .and_finally(lambda result_or_none: print(f"Finally block. Result was: {result_or_none}")) \
    .exec()
# Output:
# --- Example: Failing chain ---
# Executing Step 1 (failure)
# (Error log for ValueError)
# Overall Failure: ValueError - Failure in Step 1
# Finally block. Result was: None
```

## `.recover(recovery_supplier: Callable[[Optional[Exception]], Optional[T]]) -> Try[T]`
## `.recover_from(exception_type: type[EX_TYPE], recovery_supplier: Callable[[EX_TYPE], T]) -> Try[T]`
## `.recover_from_these(exception_types: list[type], recovery_supplier: Callable[[BaseException], T]) -> Try[T]`

Provide a way to supply a default/fallback value if the `Try` operation fails. `recover` is general, `recover_from` is for specific exception types.

```python
from jstreams.try_opt import try_

def fetch_config():
    # raise FileNotFoundError("config.json not found")
    raise TypeError("Bad config format")
    # return {"port": 8080}

config_opt = try_(fetch_config) \
    .recover_from(FileNotFoundError, lambda e: {"port": 9000, "error": str(e)}) \
    .recover_from(TypeError, lambda e: {"port": 7000, "error": str(e), "type_error": True}) \
    .get()

if config_opt.is_present():
    print(f"Recovered Config: {config_opt.get()}")
else:
    print("Failed to fetch or recover config.")

# If FileNotFoundError:
# (Error log for FileNotFoundError)
# Recovered Config: {'port': 9000, 'error': 'config.json not found'}

# If TypeError (as in current example):
# (Error log for TypeError)
# Recovered Config: {'port': 7000, 'error': 'Bad config format', 'type_error': True}
```

## `.on_failure_raise(exception_supplier: Callable[[], Exception]) -> Try[T]`

If the `Try` fails, instead of just logging and returning an empty `Opt`, raise a custom exception provided by `exception_supplier`.

```python
from jstreams.try_opt import try_

class MyCustomError(Exception):
    pass

def critical_task():
    raise RuntimeError("A critical runtime error occurred")

try:
    try_(critical_task) \
        .on_failure_raise(lambda: MyCustomError("Critical task failed spectacularly")) \
        .exec()
except MyCustomError as e:
    print(f"Caught custom error: {e}")
# Output:
# (Error log for RuntimeError)
# Caught custom error: Critical task failed spectacularly
```

## `.or_else_try(fallback_supplier: Callable[[], Try[T]]) -> Try[T]`

If the current `Try` operation fails (after all its retries and recovery attempts), execute an alternative `Try` operation provided by `fallback_supplier`.

*   **`fallback_supplier: Callable[[], Try[T]]`**: A function that returns a new `Try[T]` instance to be executed.
*   **Returns**: A new `Try[T]` instance that encapsulates the "try-original-then-try-fallback" logic.

```python
from jstreams.try_opt import try_

primary_source_attempts = 0
def fetch_from_primary():
    global primary_source_attempts
    primary_source_attempts += 1
    print(f"Attempting primary source (attempt {primary_source_attempts})...")
    if primary_source_attempts < 2:
         raise ConnectionAbortedError("Primary unavailable")
    return "Data from Primary"

secondary_source_attempts = 0
def fetch_from_secondary():
    global secondary_source_attempts
    secondary_source_attempts += 1
    print(f"Attempting secondary source (attempt {secondary_source_attempts})...")
    # raise IOError("Secondary also unavailable")
    return "Data from Secondary"

result_opt = try_(fetch_from_primary) \
    .retry(1) \
    .or_else_try(lambda: try_(fetch_from_secondary).retry(1)) \
    .get()

print(f"Final data: {result_opt.or_else('All sources failed')}")

# Scenario 1: Primary succeeds on retry
# Attempting primary source (attempt 1)...
# (Error log for ConnectionAbortedError)
# Attempting primary source (attempt 2)...
# Final data: Data from Primary

# Scenario 2: Primary fails, Secondary succeeds
# (Assuming primary_source_attempts < 2 always raises)
# Attempting primary source (attempt 1)...
# (Error log for ConnectionAbortedError)
# Attempting primary source (attempt 2)...
# (Error log for ConnectionAbortedError)
# Attempting secondary source (attempt 1)...
# Final data: Data from Secondary
```

## `.has_failed() -> bool`

Executes the `Try` operation (including retries, handlers) via `self.get()` and returns `True` if the *original* operation path failed at any point (before recovery), even if a recovery mechanism later provided a value. Returns `False` if the original operation (including `and_then` steps) succeeded on any attempt.

*   **Returns**: `bool`.

```python
from jstreams.try_opt import try_

def operation_that_fails_but_recovers():
    raise ValueError("Initial failure")

# Example 1: Fails but recovers
try_op1 = try_(operation_that_fails_but_recovers) \
    .recover(lambda e: "Recovered Value")
# try_op1.get() # This would return Opt("Recovered Value")
print(f"try_op1 has_failed: {try_op1.has_failed()}") # Output: try_op1 has_failed: True

# Example 2: Succeeds
try_op2 = try_(lambda: "Successful Value")
# try_op2.get() # This would return Opt("Successful Value")
print(f"try_op2 has_failed: {try_op2.has_failed()}") # Output: try_op2 has_failed: False
```

## General Usage Examples for `Try`

These examples combine various `Try` methods to illustrate common patterns.

```python
from jstreams.try_opt import try_, try_of
# For the requests example, you would typically import requests
# import requests

# Example 1: Basic failure and success handling
def throw_err() -> None:
    raise ValueError("Test Error")

def return_str() -> str:
    return "test_string"

print("--- Example: Handling expected failure ---")
try_(throw_err) \
    .on_failure(lambda e: print(f"Caught expected error: {e}")) \
    .get() # or .exec() if no result is needed

print("\n--- Example: Handling success ---")
try_(return_str) \
    .on_success(lambda s: print(f"Operation succeeded with: {s}")) \
    .and_then(lambda s: print(f"Further processing on: {s.upper()}")) \
    .get()

# Example 2: Chaining multiple failure and finally handlers
print("\n--- Example: Multiple failure/finally handlers ---")
(
    try_(throw_err)
    .on_failure(lambda e: print(f"First failure handler: {e}"))
    .on_failure(lambda e: print(f"Second failure handler, type: {type(e).__name__}"))
    .and_finally(lambda val: print(f"First finally. Value (if any): {val}"))
    .and_finally(lambda val: print(f"Second finally. Status: {'Success' if val is not None else 'Failure'}"))
    .exec() # Using exec as we are only interested in side-effects
)

# Example 3: Using try_of to inject a value
print("\n--- Example: Using try_of ---")
try_of("injected_value") \
    .and_then(lambda s: print(f"Processing injected value: {s}")) \
    .on_success(lambda s: print(f"Injected value processed successfully: {s}")) \
    .get()

try_of(None) \
    .on_failure(lambda e: print(f"try_of(None) failed as expected: {e}")) \
    .get()


# Example 4: Simulating API calls with retry and recovery
# (Illustrative - requires 'requests' library and actual endpoints)
class DefaultResponse:
    def __init__(self, content="Default Content"):
        self.content = content
    def __str__(self):
        return f"<DefaultResponse: {self.content}>"

class HttpError(Exception): # Custom exception for illustration
    pass

def mock_api_call(succeed_after_attempts=3, fail_with_http_error=False):
    # This is a mock function. In a real scenario, this would make a network request.
    # For example: response = requests.get("http://example.com/api/data")
    #              response.raise_for_status() # Raises HTTPError for bad responses (4xx or 5xx)
    #              return response.json()
    global api_call_count
    api_call_count += 1
    print(f"API call attempt #{api_call_count}")
    if api_call_count < succeed_after_attempts:
        if fail_with_http_error:
            raise HttpError(f"Simulated HTTP error on attempt {api_call_count}")
        raise ConnectionError(f"Simulated connection error on attempt {api_call_count}")
    return {"data": "Successful API response"}

api_call_count = 0
print("\n--- Example: API call with retry and general recovery ---")
api_response = try_(lambda: mock_api_call(succeed_after_attempts=3)) \
    .retry(3, delay_between=0.1) \
    .recover(lambda e: DefaultResponse(f"Recovered from {type(e).__name__}")) \
    .get()
print(f"API Response (general recovery): {api_response.or_else(None)}")


api_call_count = 0 # Reset for next example
print("\n--- Example: API call with retry and specific error recovery ---")
api_response_specific = try_(lambda: mock_api_call(succeed_after_attempts=2, fail_with_http_error=True)) \
    .retry(3, delay_between=0.1) \
    .recover_from(HttpError, lambda e: DefaultResponse(f"Recovered specifically from HttpError: {e}")) \
    .recover_from(ConnectionError, lambda e: DefaultResponse(f"Recovered specifically from ConnectionError: {e}")) \
    .get()
print(f"API Response (specific recovery): {api_response_specific.or_else(None)}")

# Output of the examples:
# --- Example: Handling expected failure ---
# (Error log for ValueError: Test Error)
# Caught expected error: Test Error
#
# --- Example: Handling success ---
# Operation succeeded with: test_string
# Further processing on: TEST_STRING
#
# --- Example: Multiple failure/finally handlers ---
# (Error log for ValueError: Test Error)
# First failure handler: Test Error
# Second failure handler, type: ValueError
# First finally. Value (if any): None
# Second finally. Status: Failure
#
# --- Example: Using try_of ---
# Processing injected value: injected_value
# Injected value processed successfully: injected_value
# (Error log for ValueError: None object provided)
# try_of(None) failed as expected: None object provided
#
# --- Example: API call with retry and general recovery ---
# API call attempt #1
# (Error log for ConnectionError: Simulated connection error on attempt 1)
# API call attempt #2
# (Error log for ConnectionError: Simulated connection error on attempt 2)
# API call attempt #3
# API Response (general recovery): {'data': 'Successful API response'}
#
# --- Example: API call with retry and specific error recovery ---
# API call attempt #1
# (Error log for HttpError: Simulated HTTP error on attempt 1)
# API call attempt #2
# API Response (specific recovery): {'data': 'Successful API response'}
```
