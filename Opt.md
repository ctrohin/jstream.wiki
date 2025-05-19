# Opt Class API (`jstreams/stream.py`)

The `Opt[T]` class in `jstreams.stream.py` is a container designed to represent an optional value, meaning it may or may not contain a non-`None` value of type `T`. It provides a fluent API inspired by Java's `Optional` and similar concepts in functional programming, allowing you to chain operations that only apply if a value is present, helping to avoid explicit `None` checks and potential `AttributeError` or `TypeError` exceptions.

# **Core Concepts**

*   **Presence**: An `Opt` instance is either "present" (contains a non-`None` value) or "empty" (contains `None`).
*   **Immutability (Conceptual)**: While the `Opt` object itself is mutable internally (it holds a `__val`), its methods generally return *new* `Opt` instances rather than modifying the original in place, promoting a functional style.
*   **Fluent API**: Methods are designed to be chained together, making complex conditional logic more readable.

# **Creating Opt Instances**

*   **`Opt(val: Optional[T])`**: The constructor. Directly creates an `Opt` from a potentially `None` value.
*   **`Opt.of(value: T)`**: Creates an `Opt` from a non-`None` value. Raises `ValueError` if `value` is `None`. Useful when you expect a value to be present and want an early check.
*   **`Opt.of_nullable(value: Optional[T])`**: Creates an `Opt` from a potentially `None` value. Equivalent to `Opt(value)`.
*   **`Opt.empty() -> Opt[Any]`**: Returns a cached empty `Opt` instance.
*   **`Opt.when(condition: bool, value: T) -> Opt[T]`**: Creates an `Opt` with `value` if `condition` is `True`, otherwise returns an empty `Opt`.
*   **`Opt.when_supplied(condition: bool, supplier: Callable[[], T]) -> Opt[T]`**: If `condition` is `True`, calls `supplier()` and wraps the result in an `Opt`. Otherwise, returns an empty `Opt`. The supplier is only called if the condition is met.
*   **`Opt.try_or_empty(callable_fn: Callable[[], T], *catch_exceptions: type[BaseException]) -> Opt[T]`**: Executes `callable_fn`. Returns an `Opt` with the result on success, or an empty `Opt` if a specified exception (or any `Exception` by default) is caught.
*   **`Opt.first_present(*opts: Opt[T]) -> Opt[T]`**: Returns the first `Opt` in the provided sequence that is present. Returns empty if none are present or the sequence is empty.

```python
from jstreams.stream import Opt, Pair
import logging

# Basic creation
opt1 = Opt("hello")
opt2 = Opt(None)
opt3 = Opt.of("world") # Raises ValueError if "world" was None
opt4 = Opt.of_nullable(None)
opt5 = Opt.empty()

# Conditional creation
opt6 = Opt.when(True, 123) # Opt(123)
opt7 = Opt.when(False, 456) # Opt(None)

# Lazy conditional creation
def expensive_value_supplier():
    print("Supplying expensive value...")
    return "Expensive"
opt8 = Opt.when_supplied(True, expensive_value_supplier) # Calls supplier, Opt("Expensive")
opt9 = Opt.when_supplied(False, expensive_value_supplier) # Does NOT call supplier, Opt(None)

# Try/Catch creation
def risky_op():
    # raise ValueError("Oops")
    return "Risky Success"
opt10 = Opt.try_or_empty(risky_op, ValueError) # Opt("Risky Success") or empty if ValueError

# First present
opt11 = Opt.first_present(Opt(None), Opt("Fallback"), Opt("Another")) # Opt("Fallback")
opt12 = Opt.first_present(Opt(None), Opt(None)) # Opt(None)
```

# **Checking Presence**

*   **`is_present() -> bool`**: Returns `True` if the `Opt` contains a non-`None` value.
*   **`is_empty() -> bool`**: Returns `True` if the `Opt` contains `None`.

```python
from jstreams.stream import Opt
opt = Opt("value")
empty_opt = Opt(None)
print(f"opt is present: {opt.is_present()}") # Output: opt is present: True
print(f"empty_opt is empty: {empty_opt.is_empty()}") # Output: empty_opt is empty: True
```

# **Getting the Value**

*   **`get() -> T`**: Returns the contained value if present. Raises `ValueError` if empty.
*   **`get_actual() -> Optional[T]`**: Returns the contained value or `None` if empty. Does not raise.
*   **`or_else(val: T) -> T`**: Returns the contained value if present, otherwise returns the provided fallback `val`.
*   **`or_else_opt(val: Optional[T]) -> Optional[T]`**: Returns the contained value if present, otherwise returns the provided optional fallback `val`.
*   **`or_else_get(supplier: Callable[[], T]) -> T`**: Returns the contained value if present, otherwise calls `supplier()` and returns its result. Supplier is only called if needed.
*   **`or_else_get_opt(supplier: Callable[[], Optional[T]]) -> Optional[T]`**: Returns the contained value if present, otherwise calls `supplier()` and returns its optional result.
*   **`or_else_get_with(with_val: K, supplier: Callable[[K], T]) -> Opt[T]`**: Returns this `Opt` if present, otherwise calls `supplier(with_val)` and returns its result wrapped in an `Opt`.
*   **`or_else_get_with_opt(with_val: K, supplier: Callable[[K], Optional[T]]) -> Opt[T]`**: Returns this `Opt` if present, otherwise calls `supplier(with_val)` and returns its optional result wrapped in an `Opt`.
*   **`or_else_raise() -> T`**: Returns the contained value if present, otherwise raises `ValueError`.
*   **`or_else_raise_from(exception_supplier: Callable[[], BaseException]) -> T`**: Returns the contained value if present, otherwise calls `exception_supplier()` and raises the resulting exception.
*   **`or_opt(other: Opt[T]) -> Opt[T]`**: Returns this `Opt` if present, otherwise returns the `other` `Opt`.

```python
from jstreams.stream import Opt

opt_val = Opt("hello")
opt_none = Opt(None)

print(f"get(): {opt_val.get()}") # Output: get(): hello
# print(f"get() on None: {opt_none.get()}") # Raises ValueError

print(f"get_actual(): {opt_val.get_actual()}") # Output: get_actual(): hello
print(f"get_actual() on None: {opt_none.get_actual()}") # Output: get_actual() on None: None

print(f"or_else('default'): {opt_val.or_else('default')}") # Output: or_else('default'): hello
print(f"or_else('default'): {opt_none.or_else('default')}") # Output: or_else('default'): default

print(f"or_else_opt(None): {opt_val.or_else_opt(None)}") # Output: or_else_opt(None): hello
print(f"or_else_opt('fallback'): {opt_none.or_else_opt('fallback')}") # Output: or_else_opt('fallback'): fallback

def get_fallback():
    print("Getting fallback...")
    return "computed fallback"
print(f"or_else_get(supplier): {opt_val.or_else_get(get_fallback)}") # Output: or_else_get(supplier): hello (supplier not called)
print(f"or_else_get(supplier): {opt_none.or_else_get(get_fallback)}") # Output: Getting fallback... \n or_else_get(supplier): computed fallback

# Example of or_else_raise
# opt_none.or_else_raise() # Raises ValueError

# Example of or_else_raise_from
# class MyCustomError(Exception): pass
# opt_none.or_else_raise_from(lambda: MyCustomError("Value was missing")) # Raises MyCustomError

# Example of or_opt
opt_fallback = Opt("fallback opt")
print(f"or_opt(fallback): {opt_val.or_opt(opt_fallback).get()}") # Output: or_opt(fallback): hello
print(f"or_opt(fallback): {opt_none.or_opt(opt_fallback).get()}") # Output: or_opt(fallback): fallback opt
```

# **Conditional Actions**

*   **`if_present(action: Callable[[T], Any]) -> Opt[T]`**: Executes `action(value)` if present. Returns self.
*   **`if_present_with(with_val: K, action: Callable[[T, K], Any]) -> Opt[T]`**: Executes `action(value, with_val)` if present. Returns self.
*   **`if_not_present(action: Callable[[], Any]) -> Opt[T]`**: Executes `action()` if empty. Returns self.
*   **`if_not_present_with(with_val: K, action: Callable[[K], Any]) -> Opt[T]`**: Executes `action(with_val)` if empty. Returns self.
*   **`if_present_or_else(action: Callable[[T], Any], empty_action: Callable[[], Any]) -> Opt[T]`**: Executes `action(value)` if present, otherwise executes `empty_action()`. Returns self.
*   **`if_present_or_else_with(with_val: K, action: Callable[[T, K], Any], empty_action: Callable[[K], Any]) -> Opt[T]`**: Executes `action(value, with_val)` if present, otherwise executes `empty_action(with_val)`. Returns self.
*   **`if_matches(predicate: Union[Predicate[T], Callable[[T], bool]], action: Callable[[T], Any]) -> Opt[T]`**: Executes `action(value)` if present AND `predicate(value)` is `True`. Returns self.
*   **`if_matches_opt(predicate: Union[Predicate[Optional[T]], Callable[[Optional[T]], bool]], action: Callable[[Optional[T]], Any]) -> Opt[T]`**: Executes `action(value)` if `predicate(value)` is `True` (value can be `None`). Returns self.

```python
from jstreams.stream import Opt

opt_val = Opt(10)
opt_none = Opt(None)

opt_val.if_present(lambda x: print(f"Value is {x}")) # Output: Value is 10
opt_none.if_present(lambda x: print("This won't print")) # No output

opt_val.if_not_present(lambda: print("This won't print")) # No output
opt_none.if_not_present(lambda: print("Value is missing")) # Output: Value is missing

opt_val.if_present_or_else(lambda x: print(f"Present: {x}"), lambda: print("Empty")) # Output: Present: 10
opt_none.if_present_or_else(lambda x: print(f"Present: {x}"), lambda: print("Empty")) # Output: Empty

opt_val.if_matches(lambda x: x > 5, lambda x: print(f"{x} is > 5")) # Output: 10 is > 5
opt_val.if_matches(lambda x: x > 15, lambda x: print("This won't print")) # No output
opt_none.if_matches(lambda x: x is None, lambda x: print("This won't print")) # No output (if_matches requires presence)

opt_val.if_matches_opt(lambda x: x is not None, lambda x: print(f"Value is not None: {x}")) # Output: Value is not None: 10
opt_none.if_matches_opt(lambda x: x is None, lambda x: print("Value is None")) # Output: Value is None
```

# **Transforming the Value**

*   **`filter(predicate: Union[Predicate[T], Callable[[T], bool]]) -> Opt[T]`**: Returns this `Opt` if present and `predicate(value)` is `True`, otherwise returns an empty `Opt`.
*   **`filter_with(with_val: K, predicate: Union[PredicateWith[T, K], Callable[[T, K], bool]]) -> Opt[T]`**: Similar to `filter`, but passes `with_val` to the predicate.
*   **`map(mapper: Union[Mapper[T, V], Callable[[T], V]]) -> Opt[V]`**: If present, applies `mapper(value)` and returns the result wrapped in a new `Opt`. Otherwise, returns an empty `Opt[V]`.
*   **`map_with(with_val: K, mapper: Union[MapperWith[T, K, V], Callable[[T, K], V]]) -> Opt[V]`**: Similar to `map`, but passes `with_val` to the mapper.
*   **`flat_map(mapper: Callable[[T], Opt[V]]) -> Opt[V]`**: If present, applies `mapper(value)` (which must return an `Opt`) and returns that `Opt`. Otherwise, returns an empty `Opt[V]`. Useful for chaining operations that themselves return `Opt`.
*   **`flatten(self: Opt[Opt[U]]) -> Opt[U]`**: Flattens a nested `Opt[Opt[U]]` into `Opt[U]`.
*   **`if_present_map(is_present_mapper: Union[Mapper[T, V], Callable[[T], V]], or_else_supplier: Callable[[], Optional[V]]) -> Opt[V]`**: If present, applies `is_present_mapper` and wraps the result in an `Opt`. If empty, calls `or_else_supplier()` and wraps its result in an `Opt`.
*   **`if_present_map_with(with_val: K, is_present_mapper: Union[MapperWith[T, K, V], Callable[[T, K], V]], or_else_supplier: Callable[[K], Optional[V]]) -> Opt[V]`**: Similar to `if_present_map`, but passes `with_val` to the mapper and supplier.
*   **`instance_of(class_type: type) -> Opt[T]`**: Returns this `Opt` if present and the value is an instance of `class_type`, otherwise returns an empty `Opt`.
*   **`cast(self, class_type: type[V]) -> Opt[V]`**: Returns a new `Opt` with the same value but a different type hint. Does not perform runtime type checking or conversion.
*   **`if_matches_map(predicate: Union[Predicate[T], Callable[[T], bool]], mapper: Union[Mapper[T, Optional[V]], Callable[[T], Optional[V]]]) -> Opt[V]`**: If present and `predicate(value)` is `True`, applies `mapper(value)` and wraps the result in an `Opt`. Otherwise, returns an empty `Opt[V]`.
*   **`if_matches_map_with(with_val: K, predicate: Union[PredicateWith[T, K], Callable[[T, K], bool]], mapper: Union[MapperWith[T, K, Optional[V]], Callable[[T, K], Optional[V]]]) -> Opt[V]`**: Similar to `if_matches_map`, but passes `with_val` to the predicate and mapper.

```python
from jstreams.stream import Opt, Mapper, Predicate

opt_num = Opt(10)
opt_none = Opt(None)

# Filter
filtered_opt = opt_num.filter(lambda x: x > 5) # Opt(10)
filtered_opt_none = opt_num.filter(lambda x: x > 15) # Opt(None)
print(f"Filtered > 5: {filtered_opt.get_actual()}") # Output: Filtered > 5: 10
print(f"Filtered > 15: {filtered_opt_none.get_actual()}") # Output: Filtered > 15: None

# Map
mapped_opt = opt_num.map(lambda x: x * 2) # Opt(20)
mapped_opt_none = opt_none.map(lambda x: x * 2) # Opt(None)
print(f"Mapped: {mapped_opt.get_actual()}") # Output: Mapped: 20
print(f"Mapped None: {mapped_opt_none.get_actual()}") # Output: Mapped None: None

# Flat Map
def get_details(user_id: int) -> Opt[str]:
    if user_id > 100: return Opt(f"Details for {user_id}")
    return Opt(None)

flat_mapped_opt = Opt(101).flat_map(get_details) # Opt("Details for 101")
flat_mapped_opt_none1 = Opt(50).flat_map(get_details) # Opt(None) (mapper returned None)
flat_mapped_opt_none2 = Opt(None).flat_map(get_details) # Opt(None) (original was None)
print(f"Flat Mapped 101: {flat_mapped_opt.get_actual()}") # Output: Flat Mapped 101: Details for 101
print(f"Flat Mapped 50: {flat_mapped_opt_none1.get_actual()}") # Output: Flat Mapped 50: None
print(f"Flat Mapped None: {flat_mapped_opt_none2.get_actual()}") # Output: Flat Mapped None: None

# Flatten
nested_opt = Opt(Opt("nested value"))
flattened_opt = nested_opt.flatten() # Opt("nested value")
print(f"Flattened: {flattened_opt.get_actual()}") # Output: Flattened: nested value

# if_present_map
def process_present(x): return x.upper()
def get_missing(): return "MISSING"
opt_str = Opt("abc")
opt_none_str = Opt(None)
result1 = opt_str.if_present_map(process_present, get_missing) # Opt("ABC")
result2 = opt_none_str.if_present_map(process_present, get_missing) # Opt("MISSING")
print(f"if_present_map Present: {result1.get_actual()}") # Output: if_present_map Present: ABC
print(f"if_present_map None: {result2.get_actual()}") # Output: if_present_map None: MISSING

# instance_of / cast
class Animal: pass
class Dog(Animal): pass
class Cat(Animal): pass

opt_dog = Opt(Dog())
opt_cat = Opt(Cat())
opt_none_animal = Opt(None)

print(f"opt_dog instance_of Dog: {opt_dog.instance_of(Dog).is_present()}") # Output: opt_dog instance_of Dog: True
print(f"opt_dog instance_of Cat: {opt_dog.instance_of(Cat).is_present()}") # Output: opt_dog instance_of Cat: False
print(f"opt_none_animal instance_of Dog: {opt_none_animal.instance_of(Dog).is_present()}") # Output: opt_none_animal instance_of Dog: False

# Cast doesn't check type at runtime, just changes hint
opt_animal_hint = opt_dog.cast(Animal)
print(f"opt_animal_hint is present: {opt_animal_hint.is_present()}") # Output: opt_animal_hint is present: True
# print(f"opt_animal_hint get: {opt_animal_hint.get()}") # Output: opt_animal_hint get: <__main__.Dog object at ...>
```

# **Combining Opts**

*   **`zip(other: Opt[V]) -> Opt[Pair[T, V]]`**: If both this `Opt` and `other` are present, returns an `Opt` containing a `Pair` of their values. Otherwise, returns an empty `Opt`.
*   **`zip_with(other: Opt[V], zipper: Callable[[T, V], K]) -> Opt[K]`**: If both this `Opt` and `other` are present, applies `zipper(value1, value2)` and returns the result wrapped in an `Opt`. Otherwise, returns an empty `Opt`.
*   **`unzip(self: Opt[Pair[A, B]]) -> Pair[Opt[A], Opt[B]]`**: Transforms an `Opt` containing a `Pair` into a `Pair` of two `Opt`s. If the original `Opt` is empty, returns a `Pair` of two empty `Opt`s.

```python
from jstreams.stream import Opt, Pair

opt_name = Opt("Cristi")
opt_age = Opt(30)
opt_city = Opt(None)

# Zip
zipped_opt = opt_name.zip(opt_age) # Opt(Pair("Cristi", 30))
zipped_opt_none = opt_name.zip(opt_city) # Opt(None)
print(f"Zipped: {zipped_opt.get_actual()}") # Output: Zipped: Pair(Cristi, 30)
print(f"Zipped None: {zipped_opt_none.get_actual()}") # Output: Zipped None: None

# Zip With
def format_user(name: str, age: int) -> str:
    return f"{name} ({age})"
zipped_with_opt = opt_name.zip_with(opt_age, format_user) # Opt("Cristi (30)")
zipped_with_opt_none = opt_name.zip_with(opt_city, format_user) # Opt(None)
print(f"Zipped With: {zipped_with_opt.get_actual()}") # Output: Zipped With: Cristi (30)
print(f"Zipped With None: {zipped_with_opt_none.get_actual()}") # Output: Zipped With None: None

# Unzip
opt_pair = Opt(Pair("left", "right"))
pair_of_opts = opt_pair.unzip() # Pair(Opt("left"), Opt("right"))
print(f"Unzipped Left: {pair_of_opts.left().get_actual()}") # Output: Unzipped Left: left
print(f"Unzipped Right: {pair_of_opts.right().get_actual()}") # Output: Unzipped Right: right

opt_empty_pair = Opt(None)
pair_of_opts_empty = opt_empty_pair.unzip() # Pair(Opt(None), Opt(None))
print(f"Unzipped Empty Left: {pair_of_opts_empty.left().get_actual()}") # Output: Unzipped Empty Left: None
```

# **Converting to Stream**

*   **`stream() -> Stream[T]`**: Returns a `Stream` containing the value if present, or an empty `Stream` if empty.
*   **`flat_stream() -> Stream[T]`**: Returns a `Stream` containing the value if present and not iterable, or a `Stream` containing elements if the value is an iterable. Returns an empty `Stream` if empty.

```python
from jstreams.stream import Opt, Stream

opt_val = Opt([1, 2, 3])
opt_single = Opt("abc")
opt_none = Opt(None)

# stream()
stream_from_list_opt = opt_val.stream() # Stream([list])
stream_from_single_opt = opt_single.stream() # Stream(["abc"])
stream_from_none_opt = opt_none.stream() # Stream([])

print(f"Stream from list Opt (to_list): {stream_from_list_opt.to_list()}") # Output: Stream from list Opt (to_list): [[1, 2, 3]]
print(f"Stream from single Opt (to_list): {stream_from_single_opt.to_list()}") # Output: Stream from single Opt (to_list): ['abc']
print(f"Stream from None Opt (to_list): {stream_from_none_opt.to_list()}") # Output: Stream from None Opt (to_list): []

# flat_stream()
flat_stream_from_list_opt = opt_val.flat_stream() # Stream([1, 2, 3])
flat_stream_from_single_opt = opt_single.flat_stream() # Stream(["abc"])
flat_stream_from_none_opt = opt_none.flat_stream() # Stream([])

print(f"Flat Stream from list Opt (to_list): {flat_stream_from_list_opt.to_list()}") # Output: Flat Stream from list Opt (to_list): [1, 2, 3]
print(f"Flat Stream from single Opt (to_list): {flat_stream_from_single_opt.to_list()}") # Output: Flat Stream from single Opt (to_list): ['abc']
print(f"Flat Stream from None Opt (to_list): {flat_stream_from_none_opt.to_list()}") # Output: Flat Stream from None Opt (to_list): []
```

# **Other Methods**

*   **`peek(action: Callable[[T], Any]) -> Opt[T]`**: Alias for `if_present`.

```python
from jstreams.stream import Opt
Opt("peek value").peek(lambda x: print(f"Peeked: {x}")) # Output: Peeked: peek value
```

This covers the main API of the `Opt` class! It's designed to make working with potentially missing values much cleaner.