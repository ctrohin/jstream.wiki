# Inversion of Control (IoC) Container and Dependency Injection

The `ioc.py` module provides a simple Inversion of Control (IoC) container and a set of decorators and helper functions for Dependency Injection (DI) in Python. It allows you to manage application components (services, configurations, etc.) and their dependencies in a centralized way, promoting loose coupling and testability.

# Core Concepts

*   **IoC Container**: A central registry (`_Injector` singleton, accessed via `injector()`) that holds and manages application components and configuration variables.
*   **Dependency Injection**: The process where the container "injects" required dependencies into components, rather than components creating or looking up dependencies themselves.
*   **Components (Beans)**: Objects managed by the container. Typically classes decorated with `@component` or `@service`, or objects returned by methods in `@configuration` classes.
*   **Configuration Variables**: Simple values (like strings, numbers, lists) managed by the container, often representing application settings. Provided via `@provide_variable` in `@configuration` classes.
*   **Qualifiers**: String identifiers used to distinguish between multiple components or variables of the same type.
*   **Profiles**: String identifiers used to group components and variables, allowing different configurations to be active in different environments (e.g., "dev", "prod"). Only components/variables matching the active profile or the default profile are available.
*   **Injection Strategies**: How components are instantiated (`EAGER` - on startup, `LAZY` - on first request).
*   **Injection Methods**: Various ways dependencies can be injected (constructor args, method args, class attributes, properties).

# Classes

## `Strategy(Enum)`

An enumeration defining the instantiation strategy for components.

*   `EAGER`: The component is instantiated as soon as the configuration defining it is processed.
*   `LAZY`: The component is instantiated only when it is first requested via injection.

```python
from jstreams.ioc import Strategy

print(Strategy.EAGER) # Output: Strategy.EAGER
print(Strategy.LAZY)  # Output: Strategy.LAZY
```

## `Dependency`

Represents a request for a mandatory dependency by its type and optional qualifier. Used within decorators like `@resolve`.

*   **`Dependency(typ: type, qualifier: Optional[str] = None)`**: Constructor.
    *   `typ`: The type of the dependency.
    *   `qualifier`: The optional qualifier string.

```python
from jstreams.ioc import Dependency

# Request a mandatory dependency of type MyService with qualifier "main"
main_service_dep = Dependency(MyService, qualifier="main")
```

## `OptionalDependency`

Represents a request for an optional dependency by its type and optional qualifier. Used within decorators like `@resolve`. If the dependency is not found, `None` will be injected.

*   **`OptionalDependency(typ: type, qualifier: Optional[str] = None)`**: Constructor.
    *   `typ`: The type of the dependency.
    *   `qualifier`: The optional qualifier string.

```python
from jstreams.ioc import OptionalDependency

# Request an optional dependency of type Logger with qualifier "debug"
debug_logger_dep = OptionalDependency(Logger, qualifier="debug")
```

## `Variable`

Represents a request for a configuration variable by its expected type and mandatory key. Used within decorators like `@resolve`.

*   **`Variable(typ: type, key: str, is_optional: bool = False)`**: Constructor.
    *   `typ`: The expected type of the variable (e.g., `str`, `int`, `list`).
    *   `key`: The mandatory key (name) of the variable.
    *   `is_optional`: If `True`, `None` will be injected if the variable is not found. If `False` (default) and the variable is not found, an error will occur.

```python
from jstreams.ioc import Variable

# Request a mandatory string variable with key "api.url"
api_url_var = Variable(str, "api.url")

# Request an optional integer variable with key "app.timeout_seconds"
timeout_var = Variable(int, "app.timeout_seconds", is_optional=True)
```

## `StrVariable`, `IntVariable`, `FloatVariable`, `ListVariable`, `DictVariable`, `SetVariable`

Convenience subclasses of `Variable` for common variable types. They pre-set the `typ` argument.

*   **`StrVariable(key: str, is_optional: bool = False)`**
*   **`IntVariable(key: str, is_optional: bool = False)`**
*   **`FloatVariable(key: str, is_optional: bool = False)`**
*   **`ListVariable(key: str, is_optional: bool = False)`**
*   **`DictVariable(key: str, is_optional: bool = False)`**
*   **`SetVariable(key: str, is_optional: bool = False)`**

```python
from jstreams.ioc import StrVariable, IntVariable

# Request a mandatory string variable with key "db.host"
db_host_var = StrVariable("db.host")

# Request an optional integer variable with key "db.port"
db_port_var = IntVariable("db.port", is_optional=True)
```

## `AutoStart`

A marker interface. If a component class implements this interface and is managed by the container, its `start()` method will be called by the container after the component is instantiated.

```python
from jstreams.ioc import AutoStart, component, Strategy

class MyService(AutoStart):
    def start(self) -> None:
        print("MyService is starting...")

# When an instance of MyService is created by the container (e.g., on first inject if LAZY, or on config load if EAGER)
# its start() method will be called.
@component(Strategy.EAGER)
class EagerStartingService(AutoStart):
    def start(self):
        print("EagerStartingService started immediately on config load.")
```

## `AutoInit`

A marker interface. If a component class implements this interface and is managed by the container, its `init()` method will be called by the container after the component is instantiated.

```python
from jstreams.ioc import AutoInit, component

class MyComponent(AutoInit):
    def init(self) -> None:
        print("MyComponent is initializing...")

# When an instance of MyComponent is created by the container, its init() method will be called.
@component() # Default strategy is LAZY
class LazyInitializingComponent(AutoInit):
    def init(self):
        print("LazyInitializingComponent initialized on first injection.")
```

## `InjectedDependency`

A wrapper class for requesting a *mandatory* dependency *lazily*. The dependency is resolved from the container only when the `InjectedDependency` instance is called (`()`) or its `.get()` method is invoked.

*   **`InjectedDependency(typ: type[T], qualifier: Optional[str] = None)`**: Constructor.
    *   `typ`: The type of the dependency.
    *   `qualifier`: The optional qualifier string.
*   **`get() -> T`**: Resolves and returns the dependency. Caches the result. Raises `ValueError` if not found.
*   **`__call__() -> T`**: Alias for `get()`.

```python
from jstreams.ioc import InjectedDependency, injector, provide

class DatabaseConnection:
    def __init__(self):
        print("DatabaseConnection instantiated.")
    def query(self, sql):
        print(f"Executing query: {sql}")

class DataRepository:
    def __init__(self):
        # Request the dependency lazily
        self.db_conn_provider = InjectedDependency(DatabaseConnection)
        print("DataRepository instantiated.")

    def fetch_data(self):
        print("Fetching data...")
        # Resolve the dependency only when needed
        db_conn = self.db_conn_provider.get() # Or self.db_conn_provider()
        db_conn.query("SELECT * FROM data")

# Setup container
injector().provide(DatabaseConnection, DatabaseConnection)
repo = DataRepository() # DataRepository is instantiated, but DatabaseConnection is not yet
print("Repository created.")
repo.fetch_data() # DatabaseConnection is instantiated here, on first use
```

## `OptionalInjectedDependency`

A wrapper class for requesting an *optional* dependency *lazily*. The dependency is resolved from the container only when the `OptionalInjectedDependency` instance is called (`()`) or its `.get()` method is invoked. Returns `None` if the dependency is not found.

*   **`OptionalInjectedDependency(typ: type[T], qualifier: Optional[str] = None)`**: Constructor.
    *   `typ`: The type of the dependency.
    *   `qualifier`: The optional qualifier string.
*   **`get() -> Optional[T]`**: Resolves and returns the dependency if found, otherwise `None`. Caches the result.
*   **`__call__() -> Optional[T]`**: Alias for `get()`.

```python
from jstreams.ioc import OptionalInjectedDependency, injector, provide

class Logger:
    def info(self, msg): print(f"[INFO] {msg}")

class Service:
    def __init__(self):
        # Request an optional logger lazily
        self.logger_provider = OptionalInjectedDependency(Logger)
        print("Service instantiated.")

    def perform_action(self):
        print("Performing action...")
        # Resolve the dependency only when needed
        logger = self.logger_provider() # Or self.logger_provider.get()
        if logger:
            logger.info("Action performed.")
        else:
            print("No logger available.")

# Scenario 1: Logger is provided
injector().provide(Logger, Logger())
svc1 = Service()
svc1.perform_action()
# Output:
# Service instantiated.
# Performing action...
# [INFO] Action performed.

# Scenario 2: Logger is NOT provided
injector().clear() # Reset container
svc2 = Service()
svc2.perform_action()
# Output:
# Service instantiated.
# Performing action...
# No logger available.
```

## `InjectedVariable`

A wrapper class for requesting a *mandatory* configuration variable *lazily*. The variable is resolved from the container only when the `InjectedVariable` instance is called (`()`) or its `.get()` method is invoked.

*   **`InjectedVariable(typ: type[T], qualifier: str)`**: Constructor.
    *   `typ`: The expected type of the variable.
    *   `qualifier`: The key (name) of the variable.
*   **`get() -> T`**: Resolves and returns the variable value. Caches the result. Raises `ValueError` if not found.
*   **`__call__() -> T`**: Alias for `get()`.

```python
from jstreams.ioc import InjectedVariable, injector, configuration, provide_variable

class AppConfig:
    def __init__(self):
        # Request a mandatory variable lazily
        self.api_key_provider = InjectedVariable(str, "api.secret_key")
        print("AppConfig instantiated.")

    def get_api_key(self) -> str:
        print("Getting API key...")
        # Resolve the variable only when needed
        return self.api_key_provider() # Or self.api_key_provider.get()

# Setup container with configuration
@configuration()
class MyConfiguration:
    @provide_variable(str, "api.secret_key")
    def secret_key_var(self) -> str:
        return "my-super-secret-key"

# MyConfiguration is processed, variable is provided
config = AppConfig() # AppConfig is instantiated, but variable value is not yet resolved
print("Config object created.")
key = config.get_api_key() # Variable is resolved here, on first use
print(f"API Key: {key}")
```

# Functions and Decorators

## `injector() -> _Injector`

Returns the singleton instance of the IoC container (`_Injector`). This is the main entry point to interact with the container programmatically.

*   **Returns**: The singleton `_Injector` instance.

```python
from jstreams.ioc import injector

container = injector()
# Use container methods like .provide(), .get(), .activate_profile(), etc.
```

## `inject(class_name: type[T], qualifier: Optional[str] = None) -> T`

Helper function to retrieve a *mandatory* dependency from the container. Equivalent to `injector().get(class_name, qualifier)`.

*   **`class_name: type[T]`**: The type of the dependency to retrieve.
*   **`qualifier: Optional[str] = None`**: The optional qualifier.
*   **Returns**: The dependency instance.
*   **Raises**: `ValueError` if the dependency is not found.

```python
from jstreams.ioc import inject, injector, provide

class MyDependency: pass
injector().provide(MyDependency, MyDependency())

# Retrieve the dependency
my_dep = inject(MyDependency)
```

## `var(class_name: type[T], qualifier: str) -> T`

Helper function to retrieve a *mandatory* configuration variable from the container. Equivalent to `injector().get_var(class_name, qualifier)`.

*   **`class_name: type[T]`**: The expected type of the variable.
*   **`qualifier: str`**: The mandatory key (qualifier) of the variable.
*   **Returns**: The variable value.
*   **Raises**: `ValueError` if the variable is not found.

```python
from jstreams.ioc import var, injector, configuration, provide_variable

@configuration()
class VarConfig:
    @provide_variable(int, "app.port")
    def app_port(self) -> int:
        return 8080

# VarConfig is processed, variable is provided
port = var(int, "app.port")
print(f"Application Port: {port}")
```

## `service(...)`

Decorator to register a class as a component (bean) in the container with a `LAZY` instantiation strategy. This is a proxy for `@component(Strategy.LAZY, ...)`.

*   **`class_name: Optional[type] = None`**: The type under which to register the component. Defaults to the decorated class itself.
*   **`qualifier: Optional[str] = None`**: The optional qualifier.
*   **`profiles: Optional[list[str]] = None`**: List of profiles for which this component is available.
*   **Returns**: The decorated class.

```python
from jstreams.ioc import service, inject

@service() # Registered as MyDefaultService, LAZY strategy
class MyDefaultService:
    def __init__(self): print("MyDefaultService instantiated (LAZY).")

@service(qualifier="special") # Registered as MySpecialService with qualifier "special", LAZY strategy
class MySpecialService:
    def __init__(self): print("MySpecialService instantiated (LAZY).")

# Components are not instantiated yet
print("Before injection...")
default_svc = inject(MyDefaultService) # MyDefaultService instantiated here
special_svc = inject(MySpecialService, qualifier="special") # MySpecialService instantiated here
print("After injection.")
```

## `component(...)`

Decorator to register a class as a component (bean) in the container with a specified instantiation strategy.

*   **`strategy: Strategy = Strategy.LAZY`**: `EAGER` or `LAZY`.
*   **`class_name: Optional[type] = None`**: The type under which to register the component. Defaults to the decorated class itself.
*   **`qualifier: Optional[str] = None`**: The optional qualifier.
*   **`profiles: Optional[list[str]] = None`**: List of profiles for which this component is available.
*   **Returns**: The decorated class.

```python
from jstreams.ioc import component, Strategy, inject

@component(Strategy.EAGER) # Registered as EagerService, EAGER strategy
class EagerService:
    def __init__(self): print("EagerService instantiated (EAGER).")

@component(Strategy.LAZY) # Registered as LazyService, LAZY strategy
class LazyService:
    def __init__(self): print("LazyService instantiated (LAZY).")

# EagerService is instantiated when its configuration is processed (e.g., when the module is imported)
print("Before injection...")
lazy_svc = inject(LazyService) # LazyService instantiated here
print("After injection.")
```

## `configuration(...)`

Decorator to mark a class as a source of component and variable definitions. Public methods within a `@configuration` class should be decorated with `@provide` or `@provide_variable`. The container processes these methods when the configuration class is defined (e.g., on module import).

*   **`profiles: Optional[list[str]] = None`**: List of profiles for which the beans defined in this configuration are available.
*   **Returns**: The decorated class.

```python
from jstreams.ioc import configuration, provide, provide_variable, inject, var

class DatabaseConfig: pass
class ApiClient: pass

@configuration()
class AppConfiguration:
    @provide(DatabaseConfig) # Provides a DatabaseConfig bean
    def database_config(self) -> DatabaseConfig:
        print("Creating DatabaseConfig...")
        return DatabaseConfig()

    @provide_variable(str, "api.base_url") # Provides a string variable
    def api_base_url(self) -> str:
        print("Providing api.base_url...")
        return "http://api.example.com"

    # This method is NOT decorated with @provide or @provide_variable, it's ignored by the container
    def _internal_helper(self):
        pass

# AppConfiguration is processed when defined. database_config() and api_base_url() are called.
# The beans/variables are registered in the container.
print("Configuration processed.")
db_cfg = inject(DatabaseConfig) # Retrieves the DatabaseConfig instance
api_url = var(str, "api.base_url") # Retrieves the variable value
print(f"API URL: {api_url}")
```

## `provide(class_name: type[T], qualifier: Optional[str] = None)`

Decorator used on methods within a `@configuration` class to indicate that the method provides a component (bean) to the container. The method's return value is registered as a component of `class_name` with the specified qualifier.

*   **`class_name: type[T]`**: The type under which to register the bean.
*   **`qualifier: Optional[str] = None`**: The optional qualifier.
*   **Returns**: The decorated method (wrapped).

```python
from jstreams.ioc import configuration, provide, inject

class ServiceInterface: pass
class ServiceImplA(ServiceInterface): pass
class ServiceImplB(ServiceInterface): pass

@configuration()
class ServiceConfiguration:
    @provide(ServiceInterface, qualifier="implA") # Provides ServiceImplA as ServiceInterface with qualifier "implA"
    def service_a(self) -> ServiceImplA:
        return ServiceImplA()

    @provide(ServiceInterface, qualifier="implB") # Provides ServiceImplB as ServiceInterface with qualifier "implB"
    def service_b(self) -> ServiceImplB:
        return ServiceImplB()

# ServiceConfiguration is processed, service_a() and service_b() are called, beans are registered.
svc_a = inject(ServiceInterface, qualifier="implA")
svc_b = inject(ServiceInterface, qualifier="implB")
```

## `provide_variable(class_name: type[T], qualifier: str)`

Decorator used on methods within a `@configuration` class to indicate that the method provides a configuration variable to the container. The method's return value is registered as a variable of `class_name` with the mandatory qualifier (key).

*   **`class_name: type[T]`**: The expected type of the variable.
*   **`qualifier: str`**: The mandatory key (qualifier) of the variable.
*   **Returns**: The decorated method (wrapped).

```python
from jstreams.ioc import configuration, provide_variable, var

@configuration()
class SettingsConfiguration:
    @provide_variable(int, "app.max_items") # Provides an integer variable with key "app.max_items"
    def max_items_setting(self) -> int:
        return 500

    @provide_variable(list, "feature.flags") # Provides a list variable with key "feature.flags"
    def feature_flags_setting(self) -> list[str]:
        return ["featA", "featB"]

# SettingsConfiguration is processed, variables are registered.
max_items = var(int, "app.max_items")
feature_flags = var(list, "feature.flags")
print(f"Max items: {max_items}, Feature flags: {feature_flags}")
```

## `validate_dependencies(dependencies: dict[str, Any]) -> None`

Internal helper function used by resolution decorators to check for invalid dependency names (e.g., private attributes). Exposed publicly but primarily for internal use or custom decorator building.

*   **`dependencies: dict[str, Any]`**: A dictionary mapping attribute/argument names to dependency definitions.
*   **Raises**: `ValueError` if any key starts with `__` (private attribute).

```python
from jstreams.ioc import validate_dependencies

# Example usage (typically internal to decorators)
# validate_dependencies({"public_field": MyDep, "__private_field": AnotherDep}) # Raises ValueError
```

## `resolve_dependencies(dependencies: dict[str, Union[type, Dependency]]) -> Callable[[type[T]], type[T]]`

Decorator to inject dependencies into class attributes based on a provided mapping. Uses type or `Dependency` objects to define the injection source. This is a legacy decorator, prefer `@resolve`.

*   **`dependencies: dict[str, Union[type, Dependency]]`**: Maps attribute names to dependency types or `Dependency` objects.
*   **Returns**: The decorated class.

```python
# Example using resolve (preferred)
# See @resolve documentation for examples.
```

## `resolve(dependencies: dict[str, Union[type, Dependency, Variable]]) -> Callable[[type[T]], type[T]]`

Decorator to inject dependencies or variables into class attributes based on a provided mapping. Uses type, `Dependency`, or `Variable` objects to define the injection source. Injection happens lazily when the attribute is first accessed.

*   **`dependencies: dict[str, Union[type, Dependency, Variable]]`**: Maps attribute names to dependency types, `Dependency` objects, or `Variable` objects.
*   **Returns**: The decorated class.

```python
from jstreams.ioc import resolve, Dependency, Variable, injector, provide, configuration, provide_variable

class ServiceA: pass
class ServiceB: pass
class ServiceC: pass

@configuration()
class MyBeans:
    @provide(ServiceA)
    def service_a(self): return ServiceA()
    @provide(ServiceB, qualifier="special")
    def service_b_special(self): return ServiceB()
    @provide_variable(str, "app.name")
    def app_name_var(self): return "MyApp"

# MyBeans configuration is processed

@resolve({
    "svc_a": ServiceA, # Inject default ServiceA
    "svc_b": Dependency(ServiceB, qualifier="special"), # Inject ServiceB with qualifier "special"
    "app_name": Variable(str, "app.name"), # Inject string variable "app.name"
    "optional_svc_c": OptionalDependency(ServiceC) # Inject optional ServiceC (will be None if not provided)
})
class MyComponent:
    # Declare attributes with type hints (optional but recommended)
    svc_a: ServiceA
    svc_b: ServiceB
    app_name: str
    optional_svc_c: Optional[ServiceC]

    def __init__(self):
        print("MyComponent instantiated.")
        # Dependencies/variables are NOT injected yet

    def use_dependencies(self):
        print("Using dependencies...")
        # Dependencies/variables are injected here on first access
        print(f"Service A: {self.svc_a}")
        print(f"Service B (special): {self.svc_b}")
        print(f"App Name: {self.app_name}")
        print(f"Optional Service C: {self.optional_svc_c}")

# Create an instance of MyComponent
comp = MyComponent()
print("Component instance created.")
# Accessing attributes triggers injection
comp.use_dependencies()
```

## `resolve_variables(variables: dict[str, Variable]) -> Callable[[type[T]], type[T]]`

Decorator to inject configuration variables into class attributes based on a provided mapping using `Variable` objects. This is a specialized version of `@resolve`. Injection happens lazily when the attribute is first accessed.

*   **`variables: dict[str, Variable]`**: Maps attribute names to `Variable` objects.
*   **Returns**: The decorated class.

```python
from jstreams.ioc import resolve_variables, StrVariable, IntVariable, injector, configuration, provide_variable

@configuration()
class VarConfig:
    @provide_variable(str, "config.host")
    def host_var(self): return "localhost"
    @provide_variable(int, "config.port")
    def port_var(self): return 5432
    @provide_variable(bool, "config.debug", profiles=["dev"])
    def debug_var(self): return True

# VarConfig is processed

@resolve_variables({
    "db_host": StrVariable("config.host"),
    "db_port": IntVariable("config.port"),
    "debug_mode": Variable(bool, "config.debug", is_optional=True) # Optional variable
})
class DatabaseClient:
    db_host: str
    db_port: int
    debug_mode: Optional[bool]

    def __init__(self):
        print("DatabaseClient instantiated.")

    def connect_info(self):
        print("Getting connection info...")
        # Variables injected on first access
        print(f"Host: {self.db_host}, Port: {self.db_port}, Debug: {self.debug_mode}")

# Create client instance
client = DatabaseClient()
print("Client instance created.")
# Accessing attributes triggers injection
client.connect_info()

# Example with profile activated
print("\n--- With 'dev' profile active ---")
injector().activate_profile("dev")
client_dev = DatabaseClient() # New instance needed as attributes are set on the class
client_dev.connect_info() # debug_mode will be True
```

## `inject_args(dependencies: dict[str, Union[type, Dependency, Variable]]) -> Callable[[Callable[..., T]], Callable[..., T]]`

Decorator to inject dependencies or variables into function/method arguments. If an argument specified in the `dependencies` mapping is *not* provided by the caller (positionally or by keyword), the container resolves and injects the corresponding dependency/variable as a keyword argument. Caller-provided arguments take precedence.

*   **`dependencies: dict[str, Union[type, Dependency, Variable]]`**: Maps argument names to dependency types, `Dependency` objects, or `Variable` objects.
*   **Returns**: The decorated function or method.
*   **Raises**: `ValueError` if a required dependency/variable cannot be resolved. `TypeError` for argument binding issues.

```python
from jstreams.ioc import inject_args, Dependency, Variable, injector, provide, configuration, provide_variable

class Logger:
    def info(self, msg): print(f"[Logger] {msg}")

class ConfigService:
    def get_setting(self, key): return f"setting_for_{key}"

@configuration()
class AppConfigAndServices:
    @provide(Logger)
    def app_logger(self): return Logger()
    @provide(ConfigService)
    def config_service(self): return ConfigService()
    @provide_variable(int, "default.limit")
    def default_limit_var(self): return 100

# Configuration processed

# Inject arguments into a standalone function
@inject_args({
    "logger": Logger, # Inject default Logger
    "setting_key": Variable(str, "some.setting.key", is_optional=True), # Inject optional variable
    "limit": IntVariable("default.limit") # Inject mandatory variable
})
def process_data(data: list, logger: Logger, setting_key: Optional[str], limit: int = 50):
    """Processes data with injected dependencies and variables."""
    logger.info(f"Processing {len(data)} items with limit {limit}")
    if setting_key:
        logger.info(f"Using setting key: {setting_key}")
    # ... processing logic ...

# Example calls:
# Injector provides logger and limit, setting_key is None
process_data([1, 2, 3])
# Output:
# [Logger] Processing 3 items with limit 100

# Injector provides logger and setting_key is None, limit is overridden by caller
process_data([1, 2, 3], limit=200)
# Output:
# [Logger] Processing 3 items with limit 200

# Injector provides logger and limit, setting_key is overridden by caller
injector().provide_variable(str, "some.setting.key", "my_custom_setting")
process_data([1, 2, 3])
# Output:
# [Logger] Processing 3 items with limit 100
# [Logger] Using setting key: my_custom_setting

# All arguments provided by caller - no injection happens
process_data([1, 2, 3], Logger(), "another_setting", 500)
# Output:
# [Logger] Processing 3 items with limit 500
```

## `autowired(class_name: type[T], qualifier: Optional[str] = None)`

Decorator for methods (often used with `@property`) that replaces the method body. When the decorated method is called, it retrieves and returns a *mandatory* dependency of `class_name` with the optional `qualifier` from the container.

*   **`class_name: type[T]`**: The type of the dependency to inject.
*   **`qualifier: Optional[str] = None`**: The optional qualifier name.
*   **Returns**: The decorated method (wrapped).

```python
from jstreams.ioc import autowired, return_wired, injector, provide

class ConfigurationService:
    def get_value(self, key): return f"Value for {key}"

injector().provide(ConfigurationService, ConfigurationService())

class AppSettings:
    @property # Use with @property for attribute-like access
    @autowired(ConfigurationService)
    def config_svc(self) -> ConfigurationService:
        # This method body is replaced by the injector call
        return return_wired(ConfigurationService) # Use return_wired for type hinting

    def get_app_value(self, key):
        # Access the injected dependency via the property
        return self.config_svc.get_value(key)

settings = AppSettings()
value = settings.get_app_value("feature_flag_x")
print(f"App value: {value}")
```

## `return_wired(class_name: type[T]) -> T`

Placeholder function used for type hinting within methods decorated with `@autowired`. It signals to type checkers that the method's return value will be a mandatory dependency provided by the injector. The function itself returns a placeholder value (`NoOp`) at runtime if called directly (which it shouldn't be when used with `@autowired`).

*   **`class_name: type[T]`**: The type that will be injected.
*   **Returns**: A placeholder value (`NoOp`), primarily for type checking.

```python
# See @autowired example above.
```

## `autowired_optional(class_name: type[T], qualifier: Optional[str] = None)`

Decorator for methods (often used with `@property`) that replaces the method body. When the decorated method is called, it retrieves and returns an *optional* dependency of `class_name` with the optional `qualifier` from the container. Returns `None` if the dependency is not found.

*   **`class_name: type[T]`**: The type of the dependency to inject.
*   **`qualifier: Optional[str] = None`**: The optional qualifier name.
*   **Returns**: The decorated method (wrapped).

```python
from jstreams.ioc import autowired_optional, return_wired_optional, injector, provide
from typing import Optional

class MetricsService:
    def record(self, event): print(f"[Metrics] {event}")

# injector().provide(MetricsService, MetricsService()) # Optional: provide the service

class Processor:
    @property # Use with @property for attribute-like access
    @autowired_optional(MetricsService)
    def metrics(self) -> Optional[MetricsService]:
        # This method body is replaced by the injector call
        return return_wired_optional(MetricsService) # Use return_wired_optional for type hinting

    def process_item(self, item):
        print(f"Processing item: {item}")
        # Access the injected dependency via the property
        if self.metrics:
            self.metrics.record(f"item_processed:{item}")

# Scenario 1: MetricsService is NOT provided
processor1 = Processor()
processor1.process_item("data1")
# Output:
# Processing item: data1

# Scenario 2: MetricsService IS provided
injector().provide(MetricsService, MetricsService())
processor2 = Processor()
processor2.process_item("data2")
# Output:
# Processing item: data2
# [Metrics] item_processed:data2
```

## `return_wired_optional(class_name: type[T]) -> Optional[T]`

Placeholder function used for type hinting within methods decorated with `@autowired_optional`. It signals to type checkers that the method's return value will be an optional dependency provided by the injector. The function itself returns `None` at runtime if called directly (which it shouldn't be when used with `@autowired_optional`).

*   **`class_name: type[T]`**: The type that will be injected.
*   **Returns**: `None`, primarily for type checking.

```python
# See @autowired_optional example above.
```

## `resolve_all() -> Callable[[type[T]], type[T]]`

Decorator to inject dependencies into *all* class attributes that have type hints (including `Optional`). It inspects the class's type annotations to determine the required dependency types. Injection happens lazily when the attribute is first accessed.

*   **Returns**: The decorated class.

```python
from jstreams.ioc import resolve_all, injector, provide
from typing import Optional

class RequiredService: pass
class AnotherService: pass

injector().provide(RequiredService, RequiredService())
# injector().provide(AnotherService, AnotherService()) # Optional: provide AnotherService

@resolve_all()
class MyAutowiredComponent:
    # These will be injected based on type hints
    required_svc: RequiredService
    optional_svc: Optional[AnotherService]
    # This will NOT be injected as it has no type hint
    not_injected = 123

    def __init__(self):
        print("MyAutowiredComponent instantiated.")

    def use_services(self):
        print("Using services...")
        # Dependencies injected on first access
        print(f"Required Service: {self.required_svc}")
        print(f"Optional Service: {self.optional_svc}")
        print(f"Not Injected: {self.not_injected}")

# Create instance
comp = MyAutowiredComponent()
print("Component instance created.")
# Accessing attributes triggers injection
comp.use_services()
```