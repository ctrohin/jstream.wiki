# Functional Pattern Matching

The `match.py` module provides a functional-style pattern matching mechanism using `Case` objects evaluated by a `Match` instance. This allows for a more declarative way to handle conditional logic based on the value of an object, similar to `switch` statements in other languages or pattern matching features in newer Python versions, but with a fluent, chainable API.

# Core Concepts

*   **`Match[T]`**: The object that holds the value being matched (`T`) and orchestrates the evaluation of cases.
*   **`Case[T, V]`**: Represents a single condition (`matching`) and the result (`V`) to return if that condition is met.
*   **`DefaultCase[T, V]`**: A special type of `Case` that always matches if reached.
*   **Evaluation**: Cases are evaluated sequentially. The result of the *first* matching case is returned. If no case matches, the result is `None` (unless `of_list_exhaustive` is used).

# Classes and Functions

## `Case[T, V]`

Represents a single case within a match expression. It pairs a condition (`matching`) with a result (`resulting`).

*   **`Case(matching: Union[T, Callable[[T], bool], Predicate[T]], resulting: Union[V, Callable[[], V]])`**: Constructor.
    *   `matching`: Can be a specific value (checked with `==`), a function `Callable[[T], bool]`, or a `Predicate[T]`.
    *   `resulting`: Can be a direct value (`V`) or a function `Callable[[], V]` (a supplier) that is called to produce the result.
*   **`matches(value: T) -> bool`**: Checks if the provided `value` satisfies this case's `matching` condition.
*   **`result() -> V`**: Returns the `resulting` value. If `resulting` was a callable, it's invoked.

```python
from jstreams.match import Case
from jstreams.predicate import is_positive # Assuming is_positive is available

# Case matching a specific value
case_for_one = Case(1, "Result is one")

# Case matching a predicate
case_for_positive = Case(is_positive, lambda: "Result is positive") # Using a supplier

print(f"case_for_one matches 1: {case_for_one.matches(1)}") # Output: case_for_one matches 1: True
print(f"case_for_one matches 2: {case_for_one.matches(2)}") # Output: case_for_one matches 2: False
print(f"case_for_positive matches 5: {case_for_positive.matches(5)}") # Output: case_for_positive matches 5: True
print(f"case_for_positive matches -2: {case_for_positive.matches(-2)}") # Output: case_for_positive matches -2: False

print(f"Result for case_for_one: {case_for_one.result()}") # Output: Result for case_for_one: Result is one
print(f"Result for case_for_positive: {case_for_positive.result()}") # Output: Result for case_for_positive: Result is positive
```

## `DefaultCase[T, V]`

A subclass of `Case` that always matches. Intended to be the last case in a match expression to provide a fallback result.

*   **`DefaultCase(resulting: Union[V, Callable[[], V]])`**: Constructor. Takes only the result/supplier.

```python
from jstreams.match import DefaultCase

default_fallback = DefaultCase("This is the default")
print(f"default_fallback matches anything (e.g., 10): {default_fallback.matches(10)}") # Output: default_fallback matches anything (e.g., 10): True
print(f"Result for default_fallback: {default_fallback.result()}") # Output: Result for default_fallback: This is the default
```

## `Match[T]`

The main class used to evaluate a value against a sequence of `Case` objects.

*   **`Match(value: T)`**: Constructor. Holds the value to be matched.
*   **`of(*cases: Case[T, V]) -> Optional[V]`**: Evaluates the value against the provided cases. Returns the result of the first matching case, or `None` if no case matches.
*   **`opt(*cases: Case[T, V]) -> Opt[V]`**: Same as `of`, but returns the result wrapped in an `Opt[V]` (or an empty `Opt` if no match).
*   **`of_list(cases: list[Optional[Case[T, V]]]) -> Optional[V]`**: Same as `of`, but takes cases as a list.
*   **`opt_list(cases: list[Optional[Case[T, V]]]) -> Opt[V]`**: Same as `opt`, but takes cases as a list.
*   **`of_list_exhaustive(cases: list[Optional[Case[T, V]]]) -> V`**: Same as `of_list`, but raises `ValueError` if no case matches.

```python
from jstreams.match import Match, Case, DefaultCase
from jstreams.predicate import is_positive, is_negative # Assuming these are available

# Example using Match.of()
value_to_match = 7

result = Match(value_to_match).of(
    Case(1, "It's one"),
    Case(5, "It's five"),
    Case(is_positive, "It's positive"), # This will match 7
    DefaultCase("It's something else") # This case is never reached for 7
)
print(f"Match result for 7: {result}") # Output: Match result for 7: It's positive

value_to_match_none = None
result_none = Match(value_to_match_none).of(
    Case(1, "It's one"),
    Case(is_positive, "It's positive"),
    DefaultCase("It's something else") # This will match None
)
print(f"Match result for None: {result_none}") # Output: Match result for None: It's something else

# Example using Match.opt()
value_to_match_negative = -3
result_opt = Match(value_to_match_negative).opt(
    Case(1, "It's one"),
    Case(is_positive, "It's positive"),
    Case(is_negative, "It's negative") # This will match -3
)
print(f"Match opt result for -3 (using get_actual): {result_opt.get_actual()}") # Output: Match opt result for -3 (using get_actual): It's negative

# Example using of_list_exhaustive
# value_to_match_unmatched = "abc"
# try:
#     Match(value_to_match_unmatched).of_list_exhaustive([
#         Case(1, "num"),
#         Case("xyz", "str")
#     ])
# except ValueError as e:
#     print(f"Caught expected error: {e}")
# Output: Caught expected error: No case matched value: abc. Match was not exhaustive.
```

## Factory Functions

Convenience functions to make creating match expressions more fluent.

*   **`case(matching: Union[T, Callable[[T], bool], Predicate[T]], resulting: Union[V, Callable[[], V]]) -> Case[T, V]`**: Creates a `Case`.
*   **`match(value: T) -> Match[T]`**: Creates a `Match` for a non-optional value.
*   **`match_opt(value: Optional[T]) -> Match[Optional[T]]`**: Creates a `Match` specifically for an optional value, allowing predicates that handle `None`.
*   **`default_case(resulting: Union[V, Callable[[], V]]) -> Case[T, V]`**: Creates a `DefaultCase`.

```python
from jstreams.match import case, match, match_opt, default_case
from jstreams.predicate import is_none, is_not_none, is_positive # Assuming these are available

# Example combining factory functions
status_code = 200

message = match(status_code).of(
    case(200, "OK"),
    case(404, "Not Found"),
    case(500, lambda: "Internal Server Error"), # Using a supplier
    default_case("Unknown Status")
)
print(f"Message for status {status_code}: {message}") # Output: Message for status 200: OK

# Example with match_opt
user_input: Optional[str] = None

input_status = match_opt(user_input).of(
    case(is_none, "Input is missing"),
    case(lambda s: len(s) == 0, "Input is empty string"),
    case(is_not_none, "Input is present")
)
print(f"Input status for {user_input}: {input_status}") # Output: Input status for None: Input is missing

user_input_present = "hello"
input_status_present = match_opt(user_input_present).of(
    case(is_none, "Input is missing"),
    case(lambda s: len(s) == 0, "Input is empty string"),
    case(is_not_none, "Input is present")
)
print(f"Input status for '{user_input_present}': {input_status_present}") # Output: Input status for 'hello': Input is present
```

This module provides a structured and readable way to implement conditional logic based on matching values or predicates.