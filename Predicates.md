# Predicate Libraries (`predicate.py` and `stream_predicates.py`)

This document outlines the API for predicate-related functionalities found in `/home/cristi/jstream/jstreams/predicate.py` and `/home/cristi/jstream/jstreams/stream_predicates.py`. These modules provide a rich set of tools for creating and combining conditions to filter and test data, primarily for use with streams and optionals.

## Predicate Module (`/home/cristi/jstream/jstreams/predicate.py`)

This module defines the base `Predicate` and `PredicateWith` classes, along with a comprehensive suite of pre-built predicate functions for common use cases.

### Core Predicate Classes

**`Predicate[T]`**
An abstract base class for predicates that test a single value.
*   **`apply(self, value: T) -> bool`**: (Abstract) Applies the condition.
*   **`or_(self, other)`**: Combines this predicate with another using logical OR.
*   **`and_(self, other)`**: Combines this predicate with another using logical AND.
*   **`__call__(self, value: T) -> bool`**: Makes predicate instances callable.
*   **`Predicate.of(predicate_fn)`**: (Static) Wraps a callable into a `Predicate` instance.

```python
from jstreams.predicate import Predicate, predicate_of

is_positive_num = predicate_of(lambda x: x > 0)
is_even_num = predicate_of(lambda x: x % 2 == 0)

is_positive_and_even = is_positive_num.and_(is_even_num)
is_positive_or_even = is_positive_num.or_(is_even_num)

print(f"is_positive_and_even(4): {is_positive_and_even(4)}") # True
print(f"is_positive_and_even(3): {is_positive_and_even(3)}") # False
print(f"is_positive_or_even(-2): {is_positive_or_even(-2)}") # True
```

**`PredicateWith[T, K]`**
An abstract base class for predicates that test a value along with an additional context value.
*   **`apply(self, value: T, with_value: K) -> bool`**: (Abstract) Applies the condition.
*   **`or_(self, other)`**: Combines with another `PredicateWith` using OR.
*   **`and_(self, other)`**: Combines with another `PredicateWith` using AND.
*   **`__call__(self, value: T, with_value: K) -> bool`**: Makes instances callable.
*   **`PredicateWith.of(predicate_fn)`**: (Static) Wraps a callable into a `PredicateWith`.

```python
from jstreams.predicate import PredicateWith, predicate_with_of

# Checks if value is greater than with_value
is_greater_than_other = predicate_with_of(lambda val, other_val: val > other_val)
print(f"is_greater_than_other(10, 5): {is_greater_than_other(10, 5)}") # True
```

### Helper Functions for Predicate Creation

*   **`predicate_of(predicate: Union[Predicate[T], Callable[[T], bool]]) -> Predicate[T]`**:
    Ensures the input is a `Predicate` instance, wrapping a callable if necessary.
*   **`predicate_with_of(predicate: Union[PredicateWith[T, K], Callable[[T, K], bool]]) -> PredicateWith[T, K]`**:
    Ensures the input is a `PredicateWith` instance, wrapping a callable if necessary.

### General Purpose Predicates

*   **`is_true(var: bool) -> bool`**: Returns `True` if `var` is `True`.
*   **`is_false(var: bool) -> bool`**: Returns `True` if `var` is `False`.
*   **`is_none(val: Any) -> bool`**: Returns `True` if `val` is `None`.
*   **`is_identity(other: Any) -> Predicate[Any]`**: Returns a predicate that checks if a value `is` the `other` object.
*   **`equals(obj: T) -> Predicate[T]`**: Returns a predicate that checks if a value `==` `obj`.
*   **`not_equals(obj: Any) -> Predicate[Any]`**: Returns a predicate that checks if a value `!=` `obj`.
*   **`is_blank(obj: Any) -> bool`**: Returns `True` if `obj` is `None` or an empty sized collection/string.
*   **`is_not_blank(obj: Any) -> bool`**: The negation of `is_blank`.
*   **`is_truthy(val: Any) -> bool`**: Returns `True` if `bool(val)` is `True`.
*   **`is_falsy(val: Any) -> bool`**: Returns `True` if `bool(val)` is `False`.
*   **`is_instance(cls: type) -> Predicate[Any]`**: Returns a predicate that checks if a value is an instance of `cls`.
*   **`has_length(length: int) -> Predicate[Optional[Sized]]`**: Returns a predicate that checks if a sized object has the specified `length`.

```python
from jstreams.predicate import is_none, equals, is_blank, is_truthy, is_instance, has_length

print(f"is_none(None): {is_none(None)}") # True
print(f"equals(5)(5): {equals(5)(5)}") # True
print(f"is_blank([]): {is_blank([])}") # True
print(f"is_truthy('hello'): {is_truthy('hello')}") # True
print(f"is_instance(str)('text'): {is_instance(str)('text')}") # True
print(f"has_length(3)('abc'): {has_length(3)('abc')}") # True
```

### Collection/Iterable Predicates

*   **`is_in(it: Iterable[Any]) -> Predicate[Any]`**: Predicate to check if a value is `in` the iterable `it`.
*   **`is_not_in(it: Iterable[Any]) -> Predicate[Any]`**: Predicate to check if a value is `not in` the iterable `it`.
*   **`contains(value: Any) -> Predicate[Optional[Union[str, Iterable[Any]]]]`**: Predicate to check if an iterable/string argument `contains` the given `value`.

```python
from jstreams.predicate import is_in, contains

my_list = [1, 2, 3]
print(f"is_in(my_list)(2): {is_in(my_list)(2)}") # True
print(f"contains(2)(my_list): {contains(2)(my_list)}") # True
print(f"contains('es')('test'): {contains('es')('test')}") # True
```

### String Predicates

(Most return `Predicate[Optional[str]]` to gracefully handle `None` inputs in stream pipelines.)

*   **`str_contains(value: str)`**: Checks if the string argument contains `value`.
*   **`str_contains_ignore_case(value: str)`**: Case-insensitive `str_contains`.
*   **`str_starts_with(value: str)`**: Checks if the string argument starts with `value`.
*   **`str_starts_with_ignore_case(value: str)`**: Case-insensitive `str_starts_with`.
*   **`str_ends_with(value: str)`**: Checks if the string argument ends with `value`.
*   **`str_ends_with_ignore_case(value: str)`**: Case-insensitive `str_ends_with`.
*   **`equals_ignore_case(value: str)`**: Checks if the string argument equals `value`, ignoring case.
*   **`str_matches(pattern: str)`**: Checks if the string argument matches regex `pattern` from the beginning (`re.match`).
*   **`str_not_matches(pattern: str)`**: Negation of `str_matches`.
*   **`str_fullmatch(pattern: str)`**: Checks if the entire string argument matches regex `pattern` (`re.fullmatch`).
*   **`str_longer_than(length: int)`**: Length is `>` `length`.
*   **`str_shorter_than(length: int)`**: Length is `<` `length`.
*   **`str_longer_than_or_eq(length: int)`**: Length is `>=` `length`.
*   **`str_shorter_than_or_eq(length: int)`**: Length is `<=` `length`.
*   **`str_is_alpha(val: Optional[str]) -> bool`**: All characters are alphabetic.
*   **`str_is_digit(val: Optional[str]) -> bool`**: All characters are digits.
*   **`str_is_alnum(val: Optional[str]) -> bool`**: All characters are alphanumeric.
*   **`str_is_lower(val: Optional[str]) -> bool`**: All cased characters are lowercase.
*   **`str_is_upper(val: Optional[str]) -> bool`**: All cased characters are uppercase.
*   **`str_is_space(val: Optional[str]) -> bool`**: All characters are whitespace.
*   **`str_is_title(val: Optional[str]) -> bool`**: String is titlecased.

```python
from jstreams.predicate import str_starts_with, str_is_digit, str_longer_than

print(f"str_starts_with('He')('Hello'): {str_starts_with('He')('Hello')}") # True
print(f"str_is_digit('123'): {str_is_digit('123')}") # True
print(f"str_longer_than(3)('hello'): {str_longer_than(3)('hello')}") # True
```

### Numeric Predicates

(Most return `Predicate[Optional[float]]` or operate on `Optional[int]` / `Optional[float]`.)

*   **`is_even(integer: Optional[int]) -> bool`**
*   **`is_odd(integer: Optional[int]) -> bool`**
*   **`is_positive(number: Optional[float]) -> bool`**: `> 0`
*   **`is_negative(number: Optional[float]) -> bool`**: `< 0`
*   **`is_zero(number: Optional[float]) -> bool`**: `== 0`
*   **`is_int(number: Optional[float]) -> bool`**: Checks if a float represents a whole number.
*   **`is_beween_closed(start, end)` / `is_in_interval(start, end)`**: `start <= number <= end`
*   **`is_beween(start, end)` / `is_in_open_interval(start, end)`**: `start < number < end`
*   **`is_beween_closed_start(start, end)`**: `start <= number < end`
*   **`is_beween_closed_end(start, end)`**: `start < number <= end`
*   **`is_higher_than(value: float)`**: `> value`
*   **`is_higher_than_or_eq(value: float)`**: `>= value`
*   **`is_less_than(value: float)`**: `< value`
*   **`is_less_than_or_eq(value: float)`**: `<= value`

```python
from jstreams.predicate import is_even, is_positive, is_in_interval, is_higher_than

print(f"is_even(4): {is_even(4)}") # True
print(f"is_positive(10.5): {is_positive(10.5)}") # True
print(f"is_in_interval(1, 5)(3.0): {is_in_interval(1, 5)(3.0)}") # True
print(f"is_higher_than(10)(15): {is_higher_than(10)(15)}") # True
```

### Higher-Order Predicates

*   **`not_(predicate)`**: Returns a predicate that negates the result of the given `predicate`. Handles `Optional` inputs to the wrapped predicate.
*   **`not_strict(predicate)`**: Similar to `not_`, but for predicates that expect non-`Optional` inputs.

```python
from jstreams.predicate import not_, is_none, is_blank

is_not_none_pred = not_(is_none)
print(f"is_not_none_pred('hello'): {is_not_none_pred('hello')}") # True

is_not_blank_strict = not_strict(lambda s: len(s) == 0) # Assuming s is non-None str
# print(f"is_not_blank_strict(''): {is_not_blank_strict('')}") # False
```

### Mapping (Dictionary) Predicates

*   **`has_key(key: Any) -> Predicate[Optional[Mapping[Any, Any]]]`**: Checks if a mapping contains `key`.
*   **`has_value(value: Any) -> Predicate[Optional[Mapping[Any, Any]]]`**: Checks if a mapping contains `value`.
*   **`is_key_in(mapping: Mapping[Any, Any]) -> Predicate[Any]`**: Checks if an argument is a key in `mapping`.
*   **`is_value_in(mapping: Mapping[Any, Any]) -> Predicate[Any]`**: Checks if an argument is a value in `mapping`.

```python
from jstreams.predicate import has_key, is_value_in

my_dict = {"a": 1, "b": 2}
print(f"has_key('a')(my_dict): {has_key('a')(my_dict)}") # True
print(f"is_value_in(my_dict)(2): {is_value_in(my_dict)(2)}") # True
```

### Default Value Provider (Utility)

*   **`default(default_val: T) -> Callable[[Optional[T]], T]`**:
    Returns a function that provides `default_val` if its input is `None`, otherwise returns the input.
    (Note: This is more of a transformer than a predicate, but resides in this module.)

```python
from jstreams.predicate import default

get_name_or_default = default("Guest")
print(f"get_name_or_default('Cristi'): {get_name_or_default('Cristi')}") # Cristi
print(f"get_name_or_default(None): {get_name_or_default(None)}") # Guest
```

## Stream Predicates Module (`/home/cristi/jstream/jstreams/stream_predicates.py`)

This module provides predicates that operate on or combine other predicates, often for use with `Stream` methods like `all_match`, `any_match`, `none_match`.

*   **`all_none(it: Iterable[Optional[Any]]) -> bool`**:
    Checks if all elements in iterable `it` are `None`.
*   **`all_not_none(it: Iterable[Optional[Any]]) -> bool`**:
    Checks if all elements in iterable `it` are not `None`.

```python
from jstreams.stream_predicates import all_none, all_not_none

print(f"all_none([None, None]): {all_none([None, None])}") # True
print(f"all_not_none(['a', 'b']): {all_not_none(['a', 'b'])}") # True
print(f"all_not_none(['a', None]): {all_not_none(['a', None])}") # False
```

*   **`all_of(predicates: Iterable[Union[Predicate[T], Callable[[T], bool]]]) -> Predicate[T]`**:
    Returns a single predicate that is `True` if an input value matches *all* of the provided `predicates`. Short-circuits.
*   **`any_of(predicates: Iterable[Union[Predicate[T], Callable[[T], bool]]]) -> Predicate[T]`**:
    Returns a single predicate that is `True` if an input value matches *any* of the provided `predicates`. Short-circuits.
*   **`none_of(predicates: Iterable[Union[Predicate[T], Callable[[T], bool]]]) -> Predicate[T]`**:
    Returns a single predicate that is `True` if an input value matches *none* of the provided `predicates`.

```python
from jstreams.stream_predicates import all_of, any_of, none_of
from jstreams.predicate import is_positive, is_even, is_odd

# For a number to be a positive even number
positive_and_even = all_of([is_positive, is_even])
print(f"positive_and_even(4): {positive_and_even(4)}") # True
print(f"positive_and_even(3): {positive_and_even(3)}") # False
print(f"positive_and_even(-2): {positive_and_even(-2)}") # False

# For a number to be positive OR odd
positive_or_odd = any_of([is_positive, is_odd])
print(f"positive_or_odd(5): {positive_or_odd(5)}") # True (positive and odd)
print(f"positive_or_odd(-3): {positive_or_odd(-3)}") # True (odd)
print(f"positive_or_odd(4): {positive_or_odd(4)}") # True (positive)
print(f"positive_or_odd(-2): {positive_or_odd(-2)}") # False

# For a number to be neither positive nor odd (i.e., zero or negative even)
neither_positive_nor_odd = none_of([is_positive, is_odd])
print(f"neither_positive_nor_odd(-2): {neither_positive_nor_odd(-2)}") # True
print(f"neither_positive_nor_odd(0): {neither_positive_nor_odd(0)}") # True
print(f"neither_positive_nor_odd(3): {neither_positive_nor_odd(3)}") # False
```