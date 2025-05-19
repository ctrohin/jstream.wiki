## Utility Functions (`jstreams/utils.py`)

The `utils.py` file contains a collection of general-purpose helper functions designed to perform common tasks related to data manipulation, type checking, and object inspection. Many of these functions are inspired by popular utility libraries like Lodash in JavaScript, providing convenient ways to work with lists, dictionaries, and other data structures.

### Table of Contents

- Type Checking and Conversion
- Null/Empty Checks and Defaults
- Dictionary Helpers
- JSON Handling
- Object/Property Extraction
- Iterable/List Manipulation (Lodash-like)
  - Array/List Chunking
  - Array/List Flattening
  - Array/List Uniqueness
  - Array/List Keying
  - Array/List Slicing/Access

### Type Checking and Conversion

*   `is_mth_or_fn(var: Any) -> bool`
    Checks if the given argument is either a function or a method.
    ```python
    from jstreams.utils import is_mth_or_fn

    def my_regular_function(): pass
    class MyClass:
        def instance_method(self): pass
        @staticmethod
        def static_method(): pass
        @classmethod
        def class_method(cls): pass

    print(is_mth_or_fn(my_regular_function))  # Output: True
    print(is_mth_or_fn(MyClass().instance_method)) # Output: True
    print(is_mth_or_fn(MyClass.static_method)) # Output: True
    print(is_mth_or_fn(MyClass.class_method)) # Output: True
    print(is_mth_or_fn(lambda x: x)) # Output: True
    print(is_mth_or_fn(123))  # Output: False
    print(is_mth_or_fn("string"))  # Output: False
    ```

*   `is_number(any_val: Any) -> bool`
    Checks if the value provided is a number (int, float) or a string representing a valid number.
    ```python
    from jstreams.utils import is_number

    print(is_number(10))  # Output: True
    print(is_number(0.5))  # Output: True
    print(is_number("123"))  # Output: True
    print(is_number("-4.5"))  # Output: True
    print(is_number("abc"))  # Output: False
    print(is_number(None))  # Output: False
    print(is_number([1, 2]))  # Output: False
    ```

*   `to_int(val: Any) -> int`
    Returns an integer representation of the given value. Raises `ValueError` if conversion is not possible or `TypeError` for inappropriate types.
    ```python
    from jstreams.utils import to_int

    print(to_int(10.9))  # Output: 10
    print(to_int("123"))  # Output: 123
    # print(to_int("abc"))  # Raises ValueError
    # print(to_int(None))  # Raises TypeError
    ```

*   `to_float(val: Any) -> float`
    Returns a float representation of the given value. Raises `ValueError` if conversion is not possible or `TypeError` for inappropriate types.
    ```python
    from jstreams.utils import to_float

    print(to_float(10))  # Output: 10.0
    print(to_float("3.14"))  # Output: 3.14
    # print(to_float("abc"))  # Raises ValueError
    # print(to_float(None))  # Raises TypeError
    ```

*   `type_of(obj: T) -> type[T]`
    Returns the type of the given object. This is a straightforward wrapper around `type()`, mainly for explicitness or potential future extensions.
    ```python
    from jstreams.utils import type_of

    print(type_of(123))  # Output: <class 'int'>
    print(type_of("hello"))  # Output: <class 'str'>
    my_list = [1, 2]
    print(type_of(my_list))  # Output: <class 'list'>
    ```

*   `to_nullable(value: T) -> Optional[T]`
    A type-hinting helper to indicate a value might be `None`. It doesn't change the value itself but aids static analysis and code readability by making the optional nature explicit.
    ```python
    from jstreams.utils import to_nullable
    from typing import Optional

    def greet(name: Optional[str]):
        if name is not None:
            print(f"Hello, {name}!")
        else:
            print("Hello, guest!")

    user_name: str = "Cristi"
    greet(to_nullable(user_name))  # Output: Hello, Cristi!
    greet(to_nullable(None))      # Output: Hello, guest!
    ```

### Null/Empty Checks and Defaults

*   `require_non_null(obj: Optional[T], message: Optional[str] = None) -> T`
    Asserts that the input object is not `None`. If it is `None`, a `ValueError` is raised with the provided message or a default one.
    ```python
    from jstreams.utils import require_non_null

    user_id = "user123"
    active_user_id = require_non_null(user_id)
    print(active_user_id)  # Output: user123

    # config_value = None
    # active_config = require_non_null(config_value, "Configuration value cannot be None")
    # Above line would raise ValueError: Configuration value cannot be None
    ```

*   `is_not_none(element: Optional[T]) -> bool`
    Checks if the given element is not `None`. Useful as a predicate in filters.
    ```python
    from jstreams.utils import is_not_none

    data = [1, None, "hello", 0, None, [1, 2]]
    filtered_data = list(filter(is_not_none, data))
    print(filtered_data)  # Output: [1, 'hello', 0, [1, 2]]
    ```

*   `is_empty_or_none(obj: Union[list, dict, str, None, Iterable]) -> bool`
    Checks if an object is `None`, or if it's a sized collection/string and is empty, or if it's a non-sized iterable and yields no items.
    ```python
    from jstreams.utils import is_empty_or_none

    print(is_empty_or_none(None))  # Output: True
    print(is_empty_or_none([]))  # Output: True
    print(is_empty_or_none({}))  # Output: True
    print(is_empty_or_none(""))  # Output: True
    print(is_empty_or_none(iter([]))) # Output: True

    print(is_empty_or_none([1, 2]))  # Output: False
    print(is_empty_or_none({"a": 1}))  # Output: False
    print(is_empty_or_none("text"))  # Output: False
    print(is_empty_or_none(iter([1]))) # Output: False
    print(is_empty_or_none(0)) # Output: False (0 is not None and not Sized in a way that len(0) is 0)
    ```

*   `identity(value: T) -> T`
    Returns the input value unchanged. Useful as a default function, a placeholder, or in functional programming contexts.
    ```python
    from jstreams.utils import identity

    print(identity(42))  # Output: 42
    print(identity("test"))  # Output: "test"
    my_object = object()
    print(identity(my_object) is my_object)  # Output: True
    ```

*   `Value(value: Optional[T])`
    A generic wrapper class to hold a mutable value, which can be `None`. It provides `get()` and `set()` methods to access and modify the wrapped value.
    ```python
    from jstreams.utils import Value

    counter = Value(0)
    print(counter.get())  # Output: 0
    counter.set(counter.get() + 1)
    print(counter.get())  # Output: 1

    current_user = Value("Alice")
    current_user.set(None)
    print(current_user.get())  # Output: None
    ```

### Dictionary Helpers

*   `as_list(dct: dict[Any, T]) -> list[T]`
    Returns a list of the dictionary's values. The order of values corresponds to insertion order in Python 3.7+.
    ```python
    from jstreams.utils import as_list

    my_dict = {"a": 10, "b": 20, "c": 30}
    values = as_list(my_dict)
    print(values)  # Output: [10, 20, 30] (in Python 3.7+)

    empty_dict = {}
    print(as_list(empty_dict))  # Output: []
    ```

*   `keys_as_list(dct: dict[T, Any]) -> list[T]`
    Returns a list of the dictionary's keys. The order of keys corresponds to insertion order in Python 3.7+.
    ```python
    from jstreams.utils import keys_as_list

    my_dict = {"name": "Cristi", "city": "Bucharest"}
    keys = keys_as_list(my_dict)
    print(keys)  # Output: ['name', 'city'] (in Python 3.7+)

    empty_dict = {}
    print(keys_as_list(empty_dict))  # Output: []
    ```

*   `dict_update(target: dict[K, V], key: K, value: V) -> None`
    Updates a dictionary in place with a key-value pair. This is a simple wrapper around `target[key] = value`.
    ```python
    from jstreams.utils import dict_update

    user_profile = {"name": "Cristi", "age": 30}
    dict_update(user_profile, "age", 31)
    print(user_profile)  # Output: {'name': 'Cristi', 'age': 31}

    dict_update(user_profile, "location", "Romania")
    print(user_profile)  # Output: {'name': 'Cristi', 'age': 31, 'location': 'Romania'}
    ```

*   `pick(source_dict: dict[K, V], keys: Iterable[K]) -> dict[K, V]`
    Creates a new dictionary composed of the key-value pairs from `source_dict` for which keys are present in the `keys` iterable.
    ```python
    from jstreams.utils import pick

    data = {"a": 1, "b": 2, "c": 3, "d": 4}
    picked_data = pick(data, ["a", "c", "e"]) # 'e' is not in data, so it's ignored
    print(picked_data)  # Output: {'a': 1, 'c': 3}

    print(pick(data, [])) # Output: {}
    ```

*   `omit(source_dict: dict[K, V], keys_to_omit: Iterable[K]) -> dict[K, V]`
    Creates a new dictionary composed of the key-value pairs from `source_dict` for which keys are *not* present in the `keys_to_omit` iterable.
    ```python
    from jstreams.utils import omit

    data = {"a": 1, "b": 2, "c": 3, "d": 4}
    omitted_data = omit(data, ["b", "d", "e"]) # 'e' is not in data, so omitting it has no effect
    print(omitted_data)  # Output: {'a': 1, 'c': 3}

    print(omit(data, [])) # Output: {'a': 1, 'b': 2, 'c': 3, 'd': 4}
    ```

### JSON Handling

*   `load_json(s: Union[str, bytes, bytearray]) -> Optional[Union[list, dict]]`
    Loads JSON from a string, bytes, or bytearray. Returns the parsed Python object (list or dict) or `None` if decoding fails.
    ```python
    from jstreams.utils import load_json

    json_string = '{"name": "Cristi", "active": true, "posts": [101, 102]}'
    parsed = load_json(json_string)
    print(parsed)  # Output: {'name': 'Cristi', 'active': True, 'posts': [101, 102]}

    invalid_json = '{"name": "Cristi", "active": true, posts: [}'
    print(load_json(invalid_json))  # Output: None
    ```

*   `load_json_ex(s: Union[str, bytes, bytearray], handler: Optional[Callable[[Exception], Any]]) -> Optional[Union[list, dict]]`
    Loads JSON similarly to `load_json`. If decoding fails and an `handler` function is provided, the handler is called with the `json.JSONDecodeError` exception. Returns `None` on error.
    ```python
    from jstreams.utils import load_json_ex

    def my_error_logger(exception):
        print(f"JSON parsing error: {exception}")

    json_string = '[1, 2, {"valid": "data"}]'
    parsed = load_json_ex(json_string, my_error_logger)
    print(parsed)  # Output: [1, 2, {'valid': 'data'}]

    invalid_json = '{"key": value_not_string}' # Invalid JSON
    parsed_invalid = load_json_ex(invalid_json, my_error_logger)
    # Output (from my_error_logger): JSON parsing error: Expecting value: line 1 column 9 (char 8)
    print(parsed_invalid)  # Output: None
    ```

### Object/Property Extraction

*   `extract(typ: type[T], val: Any, keys: list[Any], default_value: Optional[T] = None) -> Optional[T]`
    Safely extracts a nested property from dictionaries, lists, or objects using a list of keys/indices. If any part of the path doesn't exist, or the final value is `None`, it returns `default_value`. The `typ` argument is for type hinting the expected return type.
    ```python
    from jstreams.utils import extract

    data = {
        "user": {
            "name": "Cristi",
            "details": [
                {"type": "email", "value": "cristi@example.com"},
                {"type": "phone", "value": "123-456"}
            ],
            "address": None
        }
    }
    class Profile:
        def __init__(self, status):
            self.status = status
    data["user"]["profile"] = Profile("active")


    print(extract(str, data, ["user", "name"]))  # Output: Cristi
    print(extract(str, data, ["user", "details", 1, "value"]))  # Output: 123-456
    print(extract(str, data, ["user", "address", "street"], "N/A"))  # Output: N/A (address is None)
    print(extract(str, data, ["user", "profile", "status"])) # Output: active
    print(extract(str, data, ["user", "nonexistent_key"], "Not Found")) # Output: Not Found
    print(extract(list, data, ["user", "details"])) # Output: [{'type': 'email', ...}, {'type': 'phone', ...}]
    ```

### Iterable/List Manipulation (Lodash-like)

*   `each(target: Optional[Iterable[T]], action: Callable[[T], Any]) -> None`
    Iterates over an iterable and applies an `action` function to each element. Handles `None` input gracefully by doing nothing.
    ```python
    from jstreams.utils import each

    items = ["apple", "banana", "cherry"]
    def print_uppercase(fruit):
        print(fruit.upper())

    each(items, print_uppercase)
    # Output:
    # APPLE
    # BANANA
    # CHERRY

    each(None, print_uppercase) # No error, does nothing
    ```

*   `cmp_to_key(mycmp: Callable[[C, C], int]) -> type`
    Converts a traditional comparison function (like Python 2's `cmp` that returns -1, 0, or 1) into a key function suitable for `sorted()`, `min()`, `max()`, etc. The returned type is a class whose instances can be compared.
    ```python
    from jstreams.utils import cmp_to_key

    # Custom comparison for (name, age) tuples, sort by age then name
    def compare_people(p1, p2): # p1 = (name, age)
        if p1[1] < p2[1]: return -1 # Sort by age first
        if p1[1] > p2[1]: return 1
        if p1[0] < p2[0]: return -1 # Then by name
        if p1[0] > p2[0]: return 1
        return 0

    people = [("Bob", 30), ("Alice", 25), ("Charlie", 30)]
    person_key = cmp_to_key(compare_people)
    sorted_people = sorted(people, key=person_key)
    print(sorted_people)  # Output: [('Alice', 25), ('Bob', 30), ('Charlie', 30)]
    ```

*   `sort(target: list[T], comparator: Callable[[T, T], int]) -> list[T]`
    Sorts a *list* using a provided comparator function (which should behave like `cmp`). It returns a *new* sorted list, leaving the original list unchanged.
    ```python
    from jstreams.utils import sort

    # Comparator for descending numeric sort
    def reverse_numeric_compare(a, b):
        if a < b: return 1
        if a > b: return -1
        return 0

    numbers = [3, 1, 4, 1, 5, 9, 2]
    sorted_numbers_desc = sort(list(numbers), reverse_numeric_compare) # Pass a copy if target is an iterator
    print(sorted_numbers_desc)  # Output: [9, 5, 4, 3, 2, 1, 1]
    print(numbers) # Output: [3, 1, 4, 1, 5, 9, 2] (original list is unchanged)
    ```

#### Array/List Chunking

*   `chunk(data: Iterable[T], size: int) -> list[list[T]]`
    Splits an iterable into smaller lists (chunks) of a specified `size`. The last chunk may be smaller if the total number of items is not a multiple of `size`.
    ```python
    from jstreams.utils import chunk

    numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    print(chunk(numbers, 3))  # Output: [[1, 2, 3], [4, 5, 6], [7, 8, 9], [10]]
    print(chunk(range(5), 2))  # Output: [[0, 1], [2, 3], [4]]
    print(chunk([], 3))      # Output: []
    # chunk(numbers, 0) # Raises ValueError: Chunk size must be positive
    ```

#### Array/List Flattening

*   `flatten(data: Iterable[Iterable[T]]) -> list[T]`
    Flattens an iterable of iterables one level deep.
    ```python
    from jstreams.utils import flatten

    nested_list = [[1, 2], [3, 4, 5], [6]]
    print(flatten(nested_list))  # Output: [1, 2, 3, 4, 5, 6]

    list_of_tuples = [(1, 2), (3, 4)]
    print(flatten(list_of_tuples)) # Output: [1, 2, 3, 4]
    print(flatten([])) # Output: []
    ```

*   `flatten_deep(data: Iterable[Any]) -> list[Any]`
    Recursively flattens a nested iterable. Strings, bytes, and bytearrays are treated as atomic elements and are not flattened further.
    ```python
    from jstreams.utils import flatten_deep

    deeply_nested = [1, [2, [3, "hello", [4, b"bytes"]], 5], 6, [7, (8, 9)]]
    print(flatten_deep(deeply_nested))
    # Output: [1, 2, 3, 'hello', 4, b'bytes', 5, 6, 7, 8, 9]

    print(flatten_deep([1, ["abc", [2, ["def"]]]])) # Output: [1, 'abc', 2, 'def']
    ```

#### Array/List Uniqueness

*   `uniq(data: Iterable[T]) -> list[T]`
    Creates a new list with unique elements from an iterable, preserving the original order of first appearance. Elements in `data` must be hashable.
    ```python
    from jstreams.utils import uniq

    numbers = [1, 2, 2, 3, 1, 4, 5, 4, 2]
    print(uniq(numbers))  # Output: [1, 2, 3, 4, 5]

    strings = ["apple", "banana", "apple", "orange", "banana"]
    print(uniq(strings))  # Output: ['apple', 'banana', 'orange']
    print(uniq([])) # Output: []
    ```

#### Array/List Keying

*   `key_by(data: Iterable[T], key_fn: Callable[[T], K]) -> dict[K, T]`
    Creates a dictionary where keys are generated by applying `key_fn` to each element of the iterable. The values are the corresponding elements. If `key_fn` produces duplicate keys, the last element encountered for that key will be its value in the dictionary.
    ```python
    from jstreams.utils import key_by

    users = [
        {"id": "u1", "name": "Cristi", "email": "cristi@example.com"},
        {"id": "u2", "name": "Ana", "email": "ana@example.com"},
        {"id": "u1", "name": "Cristian", "email": "cristian.updated@example.com"} # This will overwrite u1
    ]
    users_by_id = key_by(users, lambda user: user["id"])
    print(users_by_id)
    # Output:
    # {
    #   'u1': {'id': 'u1', 'name': 'Cristian', 'email': 'cristian.updated@example.com'},
    #   'u2': {'id': 'u2', 'name': 'Ana', 'email': 'ana@example.com'}
    # }

    words = ["apple", "banana", "apricot"]
    words_by_first_letter = key_by(words, lambda word: word[0])
    print(words_by_first_letter) # Output: {'a': 'apricot', 'b': 'banana'} ('apricot' overwrites 'apple')
    ```

#### Array/List Slicing/Access

*   `head(data: Sequence[T]) -> Optional[T]`
    Gets the first element of a sequence (e.g., list, tuple, string). Returns `None` if the sequence is empty.
    ```python
    from jstreams.utils import head

    print(head([10, 20, 30]))  # Output: 10
    print(head("hello"))      # Output: 'h'
    print(head([]))           # Output: None
    print(head((1,)))         # Output: 1
    ```

*   `tail(data: Sequence[T]) -> list[T]`
    Gets all elements of a sequence except the first. Returns an empty list if the sequence has 0 or 1 element.
    ```python
    from jstreams.utils import tail

    print(tail([10, 20, 30, 40]))  # Output: [20, 30, 40]
    print(tail("hello"))          # Output: ['e', 'l', 'l', 'o']
    print(tail([10]))             # Output: []
    print(tail([]))               # Output: []
    ```

*   `last(data: Sequence[T]) -> Optional[T]`
    Gets the last element of a sequence. Returns `None` if the sequence is empty.
    ```python
    from jstreams.utils import last

    print(last([10, 20, 30]))  # Output: 30
    print(last("hello"))      # Output: 'o'
    print(last([]))           # Output: None
    print(last((1, 2, 3)))    # Output: 3
    ```

*   `initial(data: Sequence[T]) -> list[T]`
    Gets all elements of a sequence except the last. Returns an empty list if the sequence has 0 or 1 element.
    ```python
    from jstreams.utils import initial

    print(initial([10, 20, 30, 40]))  # Output: [10, 20, 30]
    print(initial("hello"))          # Output: ['h', 'e', 'l', 'l']
    print(initial([10]))             # Output: []
    print(initial([]))               # Output: []
    ```
