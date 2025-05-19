# Class Decorators for Boilerplate Reduction, Concurrency and Error handling

The `annotations.py` module provides a collection of Python class and method decorators designed to reduce boilerplate code for common patterns like builders, getters, setters, and to add thread-safety to classes or methods.

# Boilerplate reduction decorators

## `@builder()`

A class decorator that automatically adds a static `builder()` method to the decorated class. This `builder()` method returns a `Builder` inner class instance, which provides fluent "with_*" methods for each public (non-underscore-prefixed) type-hinted field in the decorated class. Finally, the `Builder`'s `build()` method constructs and returns an instance of the decorated class.

*   **Returns**: A decorator function that modifies the class.

**Features:**
*   Generates `with_<field_name>(value)` methods on the `Builder` for each public field.
*   The `Builder.build()` method instantiates the decorated class and sets the fields.
*   Does not generate `with_*` methods for fields starting with an underscore (`_`).
*   Raises `AttributeError` if a `with_*` method is called for a non-existent or private field.

```python
from jstreams.annotations import builder
from typing import Optional

@builder()
class User:
    name: str
    age: int
    email: Optional[str]
    _internal_id: str # Will not have a with_ method

    def __init__(self):
        # No explicit __init__ args needed for builder pattern here,
        # but you can have one if you want to set defaults or do other setup.
        # The builder will set attributes directly after __new__.
        self.email = None # Example default
        self._internal_id = "default_id"
        print(f"User __init__ called for {getattr(self, 'name', 'Unnamed')}")


# Using the builder
user_builder = User.builder()
user = user_builder \
    .with_name("Cristi") \
    .with_age(30) \
    .with_email("cristi@example.com") \
    .build()

print(f"User: {user.name}, Age: {user.age}, Email: {user.email}")
# Output:
# User __init__ called for Unnamed (from __new__ via builder)
# User: Cristi, Age: 30, Email: cristi@example.com

# Attempting to use with_ for a private field would raise AttributeError
# user_builder.with__internal_id("new_id") # This would fail
```

## `@getter()`

A class decorator that automatically adds public getter methods (e.g., `get_field_name()`) to the decorated class for each of its public (non-underscore-prefixed) type-hinted fields.

*   **Returns**: A decorator function that modifies the class.

```python
from jstreams.annotations import getter
from typing import Optional

@getter()
class Product:
    name: str
    price: float
    _sku: str # Private, no getter generated

    def __init__(self, name: str, price: float, sku: str):
        self.name = name
        self.price = price
        self._sku = sku

product = Product("Laptop", 999.99, "LPTP123")

print(f"Product Name: {product.get_name()}")   # Output: Product Name: Laptop
print(f"Product Price: {product.get_price()}") # Output: Product Price: 999.99
# product.get_sku() would raise AttributeError
```

## `@setter()`

A class decorator that automatically adds public setter methods (e.g., `set_field_name(value)`) to the decorated class for each of its public (non-underscore-prefixed) type-hinted fields.

*   **Returns**: A decorator function that modifies the class.

```python
from jstreams.annotations import setter
from typing import Optional

@setter()
class Config:
    host: str
    port: int
    _api_key: str # Private, no setter generated

    def __init__(self, host: str, port: int, api_key: str):
        self.host = host
        self.port = port
        self._api_key = api_key

    def display(self):
        print(f"Host: {self.host}, Port: {self.port}")

config = Config("localhost", 8080, "secret")
config.display() # Output: Host: localhost, Port: 8080

config.set_host("remote.server.com")
config.set_port(9000)
config.display() # Output: Host: remote.server.com, Port: 9000
# config.set_api_key("new_secret") would raise AttributeError
```
## `@required_args()`

A class decorator that adds a static method named `required(cls, ...)` to the decorated class. This method allows constructing an instance of the class by providing *only* the arguments for fields that are type-hinted as non-Optional and public (not starting with `_`). Optional fields are initialized to `None`.

*   **Returns**: A decorator function that modifies the class.
*   **Raises**: `TypeError` if the `required` method is called with an incorrect number or type of arguments.

```python
from jstreams.annotations import required_args
from typing import Optional

@required_args()
class DatabaseConnection:
    host: str
    port: int
    username: str
    password: str
    timeout: Optional[int] # Will be None if not provided to 'required'
    _driver: str # Private, not part of 'required'

    def __init__(self): # A no-arg __init__ is fine, 'required' sets attributes
        self.timeout = 10 # Default for optional if not set by 'required'
        self._driver = "default_driver"
        print("DatabaseConnection __init__ (may be partial before 'required' sets fields)")

    def connect_info(self):
        return f"Host: {self.host}, Port: {self.port}, User: {self.username}, Timeout: {self.timeout}"

# Use the static 'required' method
# Positional arguments must match order of declaration of required fields
conn1 = DatabaseConnection.required("localhost", 5432, "user", "pass")
print(conn1.connect_info())
# Output: Host: localhost, Port: 5432, User: user, Timeout: None (because 'required' sets it to None if not a required arg)

# Keyword arguments
conn2 = DatabaseConnection.required(
    username="admin",
    password="secure",
    host="db.example.com",
    port=1521
)
print(conn2.connect_info())
# Output: Host: db.example.com, Port: 1521, User: admin, Timeout: None
```

## `@all_args()`

A class decorator that adds a static method named `all(cls, ...)` to the decorated class. This method allows constructing an instance of the class by providing arguments for *all* public type-hinted fields (both non-Optional and Optional).

*   **Returns**: A decorator function that modifies the class.
*   **Raises**: `TypeError` if the `all` method is called with an incorrect number or type of arguments.

```python
from jstreams.annotations import all_args
from typing import Optional

@all_args()
class APIClientConfig:
    base_url: str
    api_key: str
    retries: Optional[int]
    user_agent: Optional[str]
    _internal_setting: bool # Private, not part of 'all'

    def __init__(self): # No-arg __init__ is fine
        self._internal_setting = True
        print("APIClientConfig __init__")

    def details(self):
        return f"URL: {self.base_url}, Key: {self.api_key[:4]}..., Retries: {self.retries}, Agent: {self.user_agent}"

# Use the static 'all' method
# All public type-hinted fields must be provided
client_cfg1 = APIClientConfig.all(
    "https://api.example.com",
    "secretkey123",
    3, # retries
    "MyClient/1.0" # user_agent
)
print(client_cfg1.details())
# Output: URL: https://api.example.com, Key: secr..., Retries: 3, Agent: MyClient/1.0

client_cfg2 = APIClientConfig.all(
    base_url="https://another.api",
    api_key="anotherkey456",
    retries=None, # Optional fields can be None
    user_agent=None
)
print(client_cfg2.details())
# Output: URL: https://another.api, Key: anot..., Retries: None, Agent: None
```

## `@validate_args(rules: Optional[dict[str, Predicate[Any]]] = None)`

A function or method decorator that validates arguments against their type hints at runtime. It can also apply custom validation rules using predicates.

*   **`rules (Optional[dict[str, Predicate[Any]]])`**: An optional dictionary mapping argument names to `Predicate` objects (from `jstreams.predicate`). If a rule is provided for an argument, the argument's value must satisfy the predicate.
*   **Returns**: A decorator that wraps the input function, adding argument validation.
*   **Raises**: `TypeError` if an argument's type does not match its type hint or if a custom validation rule fails.

```python
from jstreams.annotations import validate_args
from jstreams.predicate import is_positive, str_longer_than # Assuming these predicates
from typing import Optional, List

@validate_args(rules={
    "age": is_positive,
    "name": str_longer_than(1)
})
def create_user(name: str, age: int, email: Optional[str] = None, tags: List[str] = []):
    print(f"Creating user: {name}, Age: {age}, Email: {email}, Tags: {tags}")

create_user("Cristi", 30, "cristi@example.com", ["dev", "python"]) # OK

try:
    create_user("C", 30) # Fails name rule (str_longer_than(1))
except TypeError as e:
    print(f"Validation Error: {e}")
# Output: Validation Error: Argument 'name' for create_user does not match the given predicate

try:
    create_user("ValidName", -5) # Fails age rule (is_positive)
except TypeError as e:
    print(f"Validation Error: {e}")
# Output: Validation Error: Argument 'age' for create_user does not match the given predicate

try:
    create_user("ValidName", "thirty") # Fails type hint for age
except TypeError as e:
    print(f"Validation Error: {e}")
# Output: Validation Error: Argument 'age' for create_user expected type <class 'int'>, but got str.
```
# Concurrency decorators

## `@locked()`

A class decorator that makes instances of the decorated class thread-safe. It wraps attribute access (`__getattr__`, `__setattr__`, `__delattr__`) and method calls with an instance-specific `threading.RLock`. This ensures that only one thread can access or modify an instance's state at a time.

*   **Returns**: A decorator function that modifies the class, returning a thread-safe wrapper.

```python
from jstreams.annotations import locked
import threading
import time

@locked()
class SharedCounter:
    count: int

    def __init__(self):
        self.count = 0
        print(f"Counter initialized by {threading.current_thread().name}")

    def increment(self, amount: int = 1):
        print(f"Incrementing by {amount} in {threading.current_thread().name}")
        current_val = self.count # Read
        time.sleep(0.01) # Simulate work
        self.count = current_val + amount # Write
        print(f"Count is now {self.count} in {threading.current_thread().name}")

    def get_count(self) -> int:
        print(f"Getting count in {threading.current_thread().name}")
        return self.count

counter = SharedCounter()

def worker_task(c: SharedCounter, iterations: int):
    for _ in range(iterations):
        c.increment()
        # print(f"Thread {threading.current_thread().name} sees count: {c.get_count()}")

threads = []
for i in range(5):
    t = threading.Thread(target=worker_task, args=(counter, 3), name=f"Worker-{i}")
    threads.append(t)
    t.start()

for t in threads:
    t.join()

print(f"Final count: {counter.get_count()}")
# Expected Output: Final count will be 15 (5 threads * 3 increments each)
# The print statements inside increment will show interleaved execution,
# but the actual count modification will be serialized by the lock.
```

## `@synchronized_static(lock_name: Optional[str] = None)`

A function or static/class method decorator that synchronizes access using a *static* (class-level or global) reentrant lock (`threading.RLock`).

*   **`lock_name (Optional[str])`**:
    *   If provided, all functions/methods decorated with the *same* `lock_name` string will share the same underlying `RLock`. This synchronizes access across all those functions globally.
    *   If `None` (default), a default lock name is generated based on the function's module and qualified name. This lock is shared across all calls to functions/methods that generate the *same* default name. For instance methods, this means all instances of the class will share the same lock for that specific method.
*   **Returns**: A decorator that wraps the input function, adding locking.

```python
from jstreams.annotations import synchronized_static
import threading
import time

class StaticResource:
    _shared_data = []
    _another_list = []

    @synchronized_static(lock_name="my_global_resource_lock")
    def append_data(self, item): # 'self' is conventional but not used by static lock
        print(f"{threading.current_thread().name} acquiring lock for append_data...")
        StaticResource._shared_data.append(item)
        time.sleep(0.01)
        print(f"{threading.current_thread().name} releasing lock for append_data. Data: {StaticResource._shared_data}")

    @synchronized_static(lock_name="my_global_resource_lock") # Shares the same lock
    def get_data_length(self):
        print(f"{threading.current_thread().name} acquiring lock for get_data_length...")
        length = len(StaticResource._shared_data)
        print(f"{threading.current_thread().name} releasing lock for get_data_length. Length: {length}")
        return length

    @synchronized_static() # Uses a default lock name specific to this method
    def modify_another_list(self, item):
        print(f"{threading.current_thread().name} acquiring lock for modify_another_list...")
        StaticResource._another_list.append(item)
        print(f"{threading.current_thread().name} releasing lock for modify_another_list. Another List: {StaticResource._another_list}")


resource_instance = StaticResource() # Instance not strictly needed for static lock behavior

def static_task(item_to_add):
    resource_instance.append_data(item_to_add)
    resource_instance.get_data_length()
    resource_instance.modify_another_list(f"other_{item_to_add}")

threads = []
for i in range(3):
    t = threading.Thread(target=static_task, args=(i,), name=f"StaticThread-{i}")
    threads.append(t)
    t.start()

for t in threads:
    t.join()

print(f"Final shared_data: {StaticResource._shared_data}")
print(f"Final another_list: {StaticResource._another_list}")
# append_data and get_data_length will be mutually exclusive globally.
# modify_another_list will have its own independent lock.
```

## `@synchronized(lock_attribute_name: Optional[str] = None)`

An instance method decorator that synchronizes access using an *instance-specific* reentrant lock (`threading.RLock`). The lock is stored as an attribute on the instance.

*   **`lock_attribute_name (Optional[str])`**:
    *   If provided, this specific attribute name will be used to store the `RLock` on the instance. All methods on the *same instance* decorated with the *same* `lock_attribute_name` will share that instance's lock.
    *   If `None` (default), a default attribute name (`_default_instance_sync_lock`) is used.
*   **Returns**: A decorator that wraps the input method, adding instance-level locking.
*   **Raises**: `TypeError` if applied to a non-instance method or if the lock attribute cannot be set (e.g., due to `__slots__`).

```python
from jstreams.annotations import synchronized
import threading
import time

class Account:
    balance: int

    @synchronized() # Uses default lock attribute "_default_instance_sync_lock"
    def __init__(self, initial_balance: int):
        self.balance = initial_balance
        print(f"Account for {threading.current_thread().name} initialized with {initial_balance}")

    @synchronized() # Shares the same default lock as __init__ for this instance
    def deposit(self, amount: int):
        print(f"{threading.current_thread().name} depositing {amount}...")
        current = self.balance
        time.sleep(0.01) # Simulate work
        self.balance = current + amount
        print(f"{threading.current_thread().name} new balance: {self.balance}")

    @synchronized("_custom_tx_lock") # Uses a separate lock for withdrawals on this instance
    def withdraw(self, amount: int):
        print(f"{threading.current_thread().name} withdrawing {amount}...")
        if self.balance >= amount:
            current = self.balance
            time.sleep(0.01) # Simulate work
            self.balance = current - amount
            print(f"{threading.current_thread().name} new balance after withdrawal: {self.balance}")
            return True
        print(f"{threading.current_thread().name} insufficient funds for withdrawal.")
        return False

acc1 = Account(100)
acc2 = Account(50) # acc2 has its own independent locks

def account_ops(account: Account, dep_amount: int, wd_amount: int):
    account.deposit(dep_amount)
    account.withdraw(wd_amount)

threads = []
# Operations on acc1
threads.append(threading.Thread(target=account_ops, args=(acc1, 20, 30), name="Acc1-Op1"))
threads.append(threading.Thread(target=account_ops, args=(acc1, 50, 10), name="Acc1-Op2"))
# Operations on acc2 (will run concurrently with acc1 ops)
threads.append(threading.Thread(target=account_ops, args=(acc2, 10, 5), name="Acc2-Op1"))

for t in threads:
    t.start()
for t in threads:
    t.join()

print(f"Account 1 final balance: {acc1.balance}")
print(f"Account 2 final balance: {acc2.balance}")
# Deposit and __init__ on the same instance are mutually exclusive.
# Withdraw on an instance is mutually exclusive with other withdraws on the SAME instance,
# but can run concurrently with deposits on that instance.
# Operations on acc1 and acc2 are independent.
```

# Error handling decorators

## `@default_on_error(default_value: R, catch_exceptions: Optional[list[type]] = None, logger: Optional[Any] = None, log_message: str = ...)`

A function or method decorator factory that makes the decorated function return a `default_value` if it raises one of the specified `catch_exceptions`.

*   **`default_value (R)`**: The value to return if a specified exception is caught.
*   **`catch_exceptions (Optional[list[type]])`**: A list of exception types to catch. If `None` or empty, catches all `BaseException` subclasses.
*   **`logger (Optional[Any])`**: A logger-like object with an `error` or `warning` method to log the exception.
*   **`log_message (str)`**: Format string for the log message. Placeholders: `{func_name}`, `{exception}`, `{args}`, `{kwargs}`.
*   **Returns**: A decorator function.

```python
from jstreams.annotations import default_on_error
import logging

# Configure a simple logger for demonstration
logging.basicConfig(level=logging.WARNING)
my_logger = logging.getLogger("DefaultOnErrorExample")

@default_on_error(default_value=-1, catch_exceptions=[ValueError, TypeError], logger=my_logger)
def parse_number_safely(value: str) -> int:
    if value is None:
        raise TypeError("Input cannot be None")
    if not value.isdigit():
        raise ValueError(f"'{value}' is not a valid number string")
    return int(value)

print(f"Parsed '123': {parse_number_safely('123')}") # Output: Parsed '123': 123
print(f"Parsed 'abc': {parse_number_safely('abc')}")
# Output (logger): WARNING:DefaultOnErrorExample:Caught exception in parse_number_safely (<class 'ValueError'>: 'abc' is not a valid number string), returning default value.
# Output (print): Parsed 'abc': -1

print(f"Parsed None: {parse_number_safely(None)}")
# Output (logger): WARNING:DefaultOnErrorExample:Caught exception in parse_number_safely (<class 'TypeError'>: Input cannot be None), returning default value.
# Output (print): Parsed None: -1

@default_on_error(default_value=0.0) # Catches any BaseException
def safe_division(a, b):
    return a / b

print(f"10 / 0: {safe_division(10, 0)}")
# Output (logger, if configured for BaseException): ... ZeroDivisionError ...
# Output (print): 10 / 0: 0.0
```

These decorators help in writing cleaner, more maintainable, and, in some cases, safer Python code by abstracting common patterns and concerns.