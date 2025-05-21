The `collectors` module provides a suite of functions and a utility class (`Collectors`) for performing terminal operations on iterables, typically in conjunction with the `jstreams.stream.Stream` API. These collectors allow for the transformation of elements from a stream or iterable into various collection types or summary statistics.

# Standalone Collector Functions

These functions can be used directly to process iterables. While they can be used independently, they also form the basis for some of the collectors provided by the `Collectors` class.

## `grouping_by(group_by, elements)`

Groups elements of an iterable into a dictionary based on a classification function.

The classification function (`group_by`) is applied to each element, and the result is used as the key in the dictionary. Each value in the dictionary is a list of elements that produced the corresponding key.

**Signature:**
```python
def grouping_by(group_by: Callable[[T], K], elements: Iterable[T]) -> dict[K, list[T]]
```

**Parameters:**
*   `group_by (Callable[[T], K])`: The function to classify elements into groups. It takes an element and returns a key.
*   `elements (Iterable[T])`: The iterable containing elements to be grouped.

**Returns:**
*   `dict[K, list[T]]`: A dictionary where keys are the results of the `group_by` function and values are lists of elements belonging to that group.

**Example:**
```python
from jstreams.collectors import grouping_by

data = ["apple", "apricot", "banana", "blueberry", "cherry"]
grouped = grouping_by(lambda s: s[0], data)
# grouped will be:
# {
#   'a': ['apple', 'apricot'],
#   'b': ['banana', 'blueberry'],
#   'c': ['cherry']
# }
print(grouped)
```

## `grouping_by_mapping(group_by, elements, mapper)`

Groups elements of an iterable into a dictionary based on a classification function, applying a mapping function to the elements before storing them in the lists.

The classification function (`group_by`) is applied to each original element for key determination. The `mapper` function transforms each element before it's added to the list associated with its key.

**Signature:**
```python
def grouping_by_mapping(
    group_by: Callable[[T], K], elements: Iterable[T], mapper: Callable[[T], R]
) -> dict[K, list[R]]
```

**Parameters:**
*   `group_by (Callable[[T], K])`: The function to classify elements into groups. It takes an element and returns a key.
*   `elements (Iterable[T])`: The iterable containing elements to be grouped.
*   `mapper (Callable[[T], R])`: The mapping function that transforms the iterable elements into resulting elements.

**Returns:**
*   `dict[K, list[R]]`: A dictionary where keys are the results of the `group_by` function and values are mapped lists of elements belonging to that group.

**Example:**
```python
from jstreams.collectors import grouping_by_mapping

data = ["apple", "apricot", "banana", "blueberry", "cherry"]
grouped_and_mapped = grouping_by_mapping(
    group_by=lambda s: s[0],
    elements=data,
    mapper=lambda s: s.upper()
)
# grouped_and_mapped will be:
# {
#   'a': ['APPLE', 'APRICOT'],
#   'b': ['BANANA', 'BLUEBERRY'],
#   'c': ['CHERRY']
# }
print(grouped_and_mapped)
```

## `joining(separator, elements)`

Concatenates the elements of an iterable of strings into a single string, separated by the specified separator.

**Signature:**
```python
def joining(separator: str, elements: Iterable[str]) -> str
```

**Parameters:**
*   `separator (str)`: The string to use as a separator between elements.
*   `elements (Iterable[str])`: The iterable of strings to join.

**Returns:**
*   `str`: A single string resulting from joining the elements with the separator.

**Example:**
```python
from jstreams.collectors import joining

words = ["Hello", "world", "from", "Python"]
sentence = joining(" ", words)
# sentence will be: "Hello world from Python"
print(sentence)

csv_line = joining(",", ["id", "name", "value"])
# csv_line will be: "id,name,value"
print(csv_line)
```

# `Collectors` Class

Provides static methods that return collector functions. These collector functions are designed to be used with `Stream.collect_using()` to transform a stream into a different collection type or a summary value.

## `Collectors.to_list()`

Returns a collector function that accumulates stream elements into a list.

**Signature:**
```python
@staticmethod
def to_list() -> Callable[[Iterable[T]], list[T]]
```

**Returns:**
*   `Callable[[Iterable[T]], list[T]]`: A function that takes an iterable and returns a list.

**Example:**
```python
from jstreams.stream import Stream
from jstreams.collectors import Collectors

my_list = Stream([1, 2, 3, 2, 4]).collect_using(Collectors.to_list())
# my_list will be: [1, 2, 3, 2, 4]
print(my_list)
```

## `Collectors.to_set()`

Returns a collector function that accumulates stream elements into a set. Duplicate elements will be removed.

**Signature:**
```python
@staticmethod
def to_set() -> Callable[[Iterable[T]], set[T]]
```

**Returns:**
*   `Callable[[Iterable[T]], set[T]]`: A function that takes an iterable and returns a set.

**Example:**
```python
from jstreams.stream import Stream
from jstreams.collectors import Collectors

my_set = Stream([1, 2, 3, 2, 4]).collect_using(Collectors.to_set())
# my_set will be: {1, 2, 3, 4}
print(my_set)
```

## `Collectors.to_tuple()`

Returns a collector function that accumulates stream elements into a tuple.

**Signature:**
```python
@staticmethod
def to_tuple() -> Callable[[Iterable[T]], tuple[T, ...]]
```

**Returns:**
*   `Callable[[Iterable[T]], tuple[T, ...]]`: A function that takes an iterable and returns a tuple.

**Example:**
```python
from jstreams.stream import Stream
from jstreams.collectors import Collectors

my_tuple = Stream([1, 2, 3, 2, 4]).collect_using(Collectors.to_tuple())
# my_tuple will be: (1, 2, 3, 2, 4)
print(my_tuple)
```

## `Collectors.grouping_by(group_by_func)`

Returns a collector function that groups elements into a dictionary based on a classification function. The classification function (`group_by_func`) is applied to each element, and the result is used as the key in the dictionary. Each value in the dictionary is a list of elements that produced the corresponding key.

**Signature:**
```python
@staticmethod
def grouping_by(
    group_by_func: Callable[[T], K],
) -> Callable[[Iterable[T]], dict[K, list[T]]]
```

**Parameters:**
*   `group_by_func (Callable[[T], K])`: The function to classify elements into groups.

**Returns:**
*   `Callable[[Iterable[T]], dict[K, list[T]]]`: A function that takes an iterable and returns a dictionary grouped by the classification function.

**Example:**
```python
from jstreams.stream import Stream
from jstreams.collectors import Collectors

words = ["apple", "apricot", "banana", "blueberry"]
grouped_dict = Stream(words).collect_using(
    Collectors.grouping_by(lambda x: x[0])
)
# grouped_dict will be: {'a': ['apple', 'apricot'], 'b': ['banana', 'blueberry']}
print(grouped_dict)
```

## `Collectors.grouping_by_mapping(group_by_func, mapper)`

Returns a collector function that groups mapped elements into a dictionary based on a classification function. The classification function (`group_by_func`) is applied to each original element for key determination. The `mapper` function transforms each element before it's added to the list associated with its key.

**Signature:**
```python
@staticmethod
def grouping_by_mapping(
    group_by_func: Callable[[T], K],
    mapper: Callable[[T], R],
) -> Callable[[Iterable[T]], dict[K, list[R]]]
```

**Parameters:**
*   `group_by_func (Callable[[T], K])`: The function to classify elements into groups.
*   `mapper (Callable[[T], R])`: The mapping function that transforms the iterable elements.

**Returns:**
*   `Callable[[Iterable[T]], dict[K, list[R]]]`: A function that takes an iterable and returns a dictionary of grouped, mapped elements.

**Example:**
```python
from jstreams.stream import Stream
from jstreams.collectors import Collectors

words = ["apple", "apricot", "banana"]
grouped_mapped_dict = Stream(words).collect_using(
    Collectors.grouping_by_mapping(lambda x: x[0], lambda x: x.upper())
)
# grouped_mapped_dict will be: {'a': ['APPLE', 'APRICOT'], 'b': ['BANANA']}
print(grouped_mapped_dict)
```

## `Collectors.partitioning_by(condition)`

Returns a collector function that partitions elements into a dictionary based on whether they satisfy a given predicate (condition). The dictionary will have two keys: `True` and `False`.

**Signature:**
```python
@staticmethod
def partitioning_by(
    condition: Callable[[T], bool],
) -> Callable[[Iterable[T]], dict[bool, list[T]]]
```

**Parameters:**
*   `condition (Callable[[T], bool])`: The predicate used to partition elements.

**Returns:**
*   `Callable[[Iterable[T]], dict[bool, list[T]]]`: A function that takes an iterable and returns a dictionary partitioned by the condition.

**Example:**
```python
from jstreams.stream import Stream
from jstreams.collectors import Collectors

numbers = [1, 2, 3, 4, 5, 6]
partitioned_dict = Stream(numbers).collect_using(
    Collectors.partitioning_by(lambda x: x % 2 == 0)
)
# partitioned_dict will be: {True: [2, 4, 6], False: [1, 3, 5]}
print(partitioned_dict)
```

## `Collectors.partitioning_by_mapping(condition, mapper)`

Returns a collector function that partitions mapped elements into a dictionary based on whether the original elements satisfy a given predicate. The `mapper` function transforms elements before they are added to the respective lists.

**Signature:**
```python
@staticmethod
def partitioning_by_mapping(
    condition: Callable[[T], bool],
    mapper: Callable[[T], R],
) -> Callable[[Iterable[T]], dict[bool, list[R]]]
```

**Parameters:**
*   `condition (Callable[[T], bool])`: The predicate used to partition elements (applied to original elements).
*   `mapper (Callable[[T], R])`: The function to map elements before collection.

**Returns:**
*   `Callable[[Iterable[T]], dict[bool, list[R]]]`: A function that takes an iterable and returns a dictionary of partitioned, mapped elements.

**Example:**
```python
from jstreams.stream import Stream
from jstreams.collectors import Collectors

numbers = [1, 2, 3, 4]
partitioned_mapped_dict = Stream(numbers).collect_using(
    Collectors.partitioning_by_mapping(lambda x: x % 2 == 0, lambda x: x * 10)
)
# partitioned_mapped_dict will be: {True: [20, 40], False: [10, 30]}
print(partitioned_mapped_dict)
```

## `Collectors.joining(separator="")`

Returns a collector function that concatenates string elements into a single string, separated by the specified separator.

**Signature:**
```python
@staticmethod
def joining(separator: str = "") -> Callable[[Iterable[str]], str]
```

**Parameters:**
*   `separator (str, optional)`: The string to use as a separator. Defaults to `""` (empty string).

**Returns:**
*   `Callable[[Iterable[str]], str]`: A function that takes an iterable of strings and returns a single joined string.

**Example:**
```python
from jstreams.stream import Stream
from jstreams.collectors import Collectors

words = ["jstreams", "is", "cool"]

joined_string = Stream(words).collect_using(Collectors.joining(" "))
# joined_string will be: "jstreams is cool"
print(joined_string)

# Note: A stream can typically only be consumed once.
# Recreate for the next example if the original stream was consumed.
joined_string_no_sep = Stream(words).collect_using(Collectors.joining())
# joined_string_no_sep will be: "jstreamsiscool"
print(joined_string_no_sep)
```

## `Collectors.counting()`

Returns a collector function that counts the number of elements.

**Signature:**
```python
@staticmethod
def counting() -> Callable[[Iterable[Any]], int]
```

**Returns:**
*   `Callable[[Iterable[Any]], int]`: A function that takes an iterable and returns its count.

**Example:**
```python
from jstreams.stream import Stream
from jstreams.collectors import Collectors

items = [10, 20, 30, 40]
count = Stream(items).collect_using(Collectors.counting())
# count will be: 4
print(count)
```

## `Collectors.summing_int()`

Returns a collector function that sums integer elements. Assumes the iterable contains integers.

**Signature:**
```python
@staticmethod
def summing_int() -> Callable[[Iterable[int]], int]
```

**Returns:**
*   `Callable[[Iterable[int]], int]`: A function that takes an iterable of ints and returns their sum.

**Example:**
```python
from jstreams.stream import Stream
from jstreams.collectors import Collectors

numbers = [1, 2, 3, 4, 5]
total = Stream(numbers).collect_using(Collectors.summing_int())
# total will be: 15
print(total)
```

## `Collectors.summing_float()`

Returns a collector function that sums float elements. Assumes the iterable contains floats.

**Signature:**
```python
@staticmethod
def summing_float() -> Callable[[Iterable[float]], float]
```

**Returns:**
*   `Callable[[Iterable[float]], float]`: A function that takes an iterable of floats and returns their sum.

**Example:**
```python
from jstreams.stream import Stream
from jstreams.collectors import Collectors

numbers = [1.5, 2.5, 3.0]
total = Stream(numbers).collect_using(Collectors.summing_float())
# total will be: 7.0
print(total)
```

## `Collectors.averaging_int()`

Returns a collector function that calculates the average of integer elements. The result is always a float. Returns `None` if the iterable is empty.

**Signature:**
```python
@staticmethod
def averaging_int() -> Callable[[Iterable[int]], Optional[float]]
```

**Returns:**
*   `Callable[[Iterable[int]], Optional[float]]`: A function that takes an iterable of ints and returns their average as a float, or `None` if empty.

**Example:**
```python
from jstreams.stream import Stream
from jstreams.collectors import Collectors

numbers = [1, 2, 3, 4, 5]
avg = Stream(numbers).collect_using(Collectors.averaging_int())
# avg will be: 3.0
print(avg)

avg_empty = Stream([]).collect_using(Collectors.averaging_int())
# avg_empty will be: None
print(avg_empty)
```

## `Collectors.averaging_float()`

Returns a collector function that calculates the average of float elements. Returns `None` if the iterable is empty.

**Signature:**
```python
@staticmethod
def averaging_float() -> Callable[[Iterable[float]], Optional[float]]
```

**Returns:**
*   `Callable[[Iterable[float]], Optional[float]]`: A function that takes an iterable of floats and returns their average, or `None` if empty.

**Example:**
```python
from jstreams.stream import Stream
from jstreams.collectors import Collectors

numbers = [1.0, 2.5, 3.5, 5.0]
avg = Stream(numbers).collect_using(Collectors.averaging_float())
# avg will be: 3.0
print(avg)

avg_empty = Stream([]).collect_using(Collectors.averaging_float())
# avg_empty will be: None
print(avg_empty)
```

## `Collectors.max_by(comparator)`

Returns a collector function that finds the maximum element according to the provided comparator. Returns an empty `Opt` if the iterable is empty.

**Signature:**
```python
@staticmethod
def max_by(comparator: Callable[[T, T], int]) -> Callable[[Iterable[T]], Opt[T]]
```

**Parameters:**
*   `comparator (Callable[[T, T], int])`: A function that compares two elements, returning `> 0` if the first is greater, `< 0` if the second is greater, `0` if equal.

**Returns:**
*   `Callable[[Iterable[T]], Opt[T]]`: A function that takes an iterable and returns an `Opt` containing the maximum element, or an empty `Opt` if none.

**Example:**
```python
from jstreams.stream import Stream, Opt
from jstreams.collectors import Collectors

items = [{"name": "A", "value": 10}, {"name": "B", "value": 5}, {"name": "C", "value": 15}]

def compare_items_value(item1, item2):
    if item1["value"] > item2["value"]: return 1
    if item1["value"] < item2["value"]: return -1
    return 0

max_opt: Opt[dict] = Stream(items).collect_using(Collectors.max_by(compare_items_value))
if max_opt.is_present():
    # max_opt.get() will be: {"name": "C", "value": 15}
    print(f"Max item: {max_opt.get()}")
else:
    print("No max item found.")

empty_max_opt: Opt[dict] = Stream([]).collect_using(Collectors.max_by(compare_items_value))
# empty_max_opt.is_present() will be False
print(f"Is max present in empty stream? {empty_max_opt.is_present()}")
```

## `Collectors.min_by(comparator)`

Returns a collector function that finds the minimum element according to the provided comparator. Returns an empty `Opt` if the iterable is empty.

**Signature:**
```python
@staticmethod
def min_by(comparator: Callable[[T, T], int]) -> Callable[[Iterable[T]], Opt[T]]
```

**Parameters:**
*   `comparator (Callable[[T, T], int])`: A function that compares two elements, returning `> 0` if the first is greater, `< 0` if the second is greater, `0` if equal.

**Returns:**
*   `Callable[[Iterable[T]], Opt[T]]`: A function that takes an iterable and returns an `Opt` containing the minimum element, or an empty `Opt` if none.

**Example:**
```python
from jstreams.stream import Stream, Opt
from jstreams.collectors import Collectors

items = [{"name": "A", "value": 10}, {"name": "B", "value": 5}, {"name": "C", "value": 15}]

def compare_items_value(item1, item2):
    if item1["value"] > item2["value"]: return 1
    if item1["value"] < item2["value"]: return -1
    return 0

min_opt: Opt[dict] = Stream(items).collect_using(Collectors.min_by(compare_items_value))
if min_opt.is_present():
    # min_opt.get() will be: {"name": "B", "value": 5}
    print(f"Min item: {min_opt.get()}")
else:
    print("No min item found.")

empty_min_opt: Opt[dict] = Stream([]).collect_using(Collectors.min_by(compare_items_value))
# empty_min_opt.is_present() will be False
print(f"Is min present in empty stream? {empty_min_opt.is_present()}")
```