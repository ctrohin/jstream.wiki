# Object-Oriented Tuples (Pair and Triplet)

The `tuples.py` module provides `Pair` and `Triplet` classes as object-oriented alternatives to Python's built-in 2-element and 3-element tuples. These classes offer named accessors (`.left()`, `.right()`, `.middle()`) and come with helper functions for creation and predicate-based matching.

# Core Classes

## `Pair[T, V]`

A generic class representing an ordered pair of two values.

*   **`Pair(left: T, right: V)`**: Constructor.
*   **`left() -> T`**: Returns the left value.
*   **`right() -> V`**: Returns the right value.
*   Supports equality (`==`) and hashing (`hash()`), making `Pair` objects usable in sets or as dictionary keys.

```python
from jstreams.tuples import Pair, pair, pair_of

# Creation
p1 = Pair("apple", 10)
p2 = pair("banana", 20) # Using helper function
p3 = pair_of(("cherry", 30)) # From a tuple

# Accessing values
print(f"p1 left: {p1.left()}, p1 right: {p1.right()}")
# Output: p1 left: apple, p1 right: 10

# Equality and Hashing
p_a = Pair(1, 'a')
p_b = Pair(1, 'a')
p_c = Pair(2, 'a')

print(f"p_a == p_b: {p_a == p_b}") # Output: p_a == p_b: True
print(f"p_a == p_c: {p_a == p_c}") # Output: p_a == p_c: False

my_set = {p_a, p_b, p_c}
print(f"Set of Pairs: {len(my_set)}") # Output: Set of Pairs: 2 (p_a and p_b are considered equal)
```

## `Triplet[T, V, K]`

A generic class representing an ordered triplet of three values. It inherits from `Pair[T, K]`, using `left` and `right` for the first and third elements, and adds a `middle` element.

*   **`Triplet(left: T, middle: V, right: K)`**: Constructor.
*   **`left() -> T`**: Returns the left (first) value.
*   **`middle() -> V`**: Returns the middle (second) value.
*   **`right() -> K`**: Returns the right (third) value.
*   Supports equality (`==`) and hashing (`hash()`).

```python
from jstreams.tuples import Triplet, triplet, triplet_of

# Creation
t1 = Triplet("apple", "red", 10)
t2 = triplet("banana", "yellow", 20) # Using helper function
t3 = triplet_of(("cherry", "dark red", 30)) # From a tuple

# Accessing values
print(f"t1: left={t1.left()}, middle={t1.middle()}, right={t1.right()}")
# Output: t1: left=apple, middle=red, right=10

# Equality
trip_a = Triplet(1, 'a', True)
trip_b = Triplet(1, 'a', True)
trip_c = Triplet(1, 'b', True)

print(f"trip_a == trip_b: {trip_a == trip_b}") # Output: trip_a == trip_b: True
print(f"trip_a == trip_c: {trip_a == trip_c}") # Output: trip_a == trip_c: False
```

# Helper Functions for Creation

*   **`pair(left: T, right: V) -> Pair[T, V]`**:
    A convenience function to create a `Pair` instance.
*   **`triplet(left: T, middle: V, right: K) -> Triplet[T, V, K]`**:
    A convenience function to create a `Triplet` instance.
*   **`pair_of(values: tuple[T, V]) -> Pair[T, V]`**:
    Creates a `Pair` from a 2-element tuple.
*   **`triplet_of(values: tuple[T, V, K]) -> Triplet[T, V, K]`**:
    Creates a `Triplet` from a 3-element tuple.

```python
from jstreams.tuples import pair, triplet, pair_of, triplet_of

p = pair("key", "value")
print(f"Pair created with helper: {p.left()} -> {p.right()}")
# Output: Pair created with helper: key -> value

t = triplet(10, 20, 30)
print(f"Triplet created with helper: {t.left()}, {t.middle()}, {t.right()}")
# Output: Triplet created with helper: 10, 20, 30

tuple_for_pair = ("item1", 100)
p_from_tuple = pair_of(tuple_for_pair)
print(f"Pair from tuple: {p_from_tuple.left()} / {p_from_tuple.right()}")
# Output: Pair from tuple: item1 / 100
```

# Predicate Functions for Matching

These functions return `Predicate` objects (from `jstreams.predicate`) that can be used to filter or test `Pair` or `Triplet` instances, often within a `Stream`.

*   **`left_matches(predicate_arg: Union[Predicate[T], Callable[[T], bool]]) -> Predicate[Pair[Any, Any]]`**:
    Creates a predicate that checks if the `left` value of a `Pair` (or `Triplet`) matches the given `predicate_arg`.

*   **`right_matches(predicate_arg: Union[Predicate[V], Callable[[V], bool]]) -> Predicate[Pair[Any, Any]]`**:
    Creates a predicate that checks if the `right` value of a `Pair` (or `Triplet`) matches the given `predicate_arg`.

*   **`middle_matches(predicate_arg: Union[Predicate[V], Callable[[V], bool]]) -> Predicate[Triplet[Any, Any, Any]]`**:
    Creates a predicate that checks if the `middle` value of a `Triplet` matches the given `predicate_arg`.

```python
from jstreams.tuples import Pair, Triplet, left_matches, right_matches, middle_matches
from jstreams.predicate import is_positive, str_starts_with # Assuming these are available
from jstreams.stream import Stream # For stream example

# Example data
pairs = [Pair("apple", 10), Pair("banana", -5), Pair("apricot", 20)]
triplets = [
    Triplet("user1", "active", 100),
    Triplet("user2", "inactive", 50),
    Triplet("user3", "active", 150)
]

# Using left_matches
starts_with_a = left_matches(str_starts_with("a"))
filtered_pairs_left = Stream.of(pairs).filter(starts_with_a).to_list()
print(f"Pairs starting with 'a': {[(p.left(), p.right()) for p in filtered_pairs_left]}")
# Output: Pairs starting with 'a': [('apple', 10), ('apricot', 20)]

# Using right_matches
right_is_positive = right_matches(is_positive) # is_positive from jstreams.predicate
filtered_pairs_right = Stream.of(pairs).filter(right_is_positive).to_list()
print(f"Pairs with positive right value: {[(p.left(), p.right()) for p in filtered_pairs_right]}")
# Output: Pairs with positive right value: [('apple', 10), ('apricot', 20)]

# Using middle_matches
middle_is_active = middle_matches(lambda status: status == "active")
filtered_triplets_middle = Stream.of(triplets).filter(middle_is_active).to_list()
print(f"Triplets with middle 'active': {[(t.left(), t.middle(), t.right()) for t in filtered_triplets_middle]}")
# Output: Triplets with middle 'active': [('user1', 'active', 100), ('user3', 'active', 150)]

# Combining predicates
# Find pairs where left starts with 'a' AND right is positive
filtered_combined = Stream.of(pairs).filter(
    starts_with_a.and_(right_is_positive)
).to_list()
print(f"Combined filter: {[(p.left(), p.right()) for p in filtered_combined]}")
# Output: Combined filter: [('apple', 10), ('apricot', 20)]
```

This module enhances working with fixed-size tuples by providing clear, named access and convenient predicate generation for more expressive data manipulation.