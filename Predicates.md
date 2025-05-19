## Predicates
Predicates are functions and function wrappers that can be used to filter streams and optionals. **jstreams** contains a comprehensive list of predefined predicates. The names are pretty self explanatory. Here are some of the predicates included:
- is_true
- is_false
- is_none
- is_not_none
- is_in
- is_not_in
- equals
- is_blank
- default
- all_none
- all_not_none
- str_contains
- str_contains_ignore_case
- str_starts_with
- str_starts_with_ignore_case
- str_ends_with
- str_ends_with_ignore_case
- str_matches
- str_not_matches
- str_longer_than
- str_shorter_than
- str_longer_than_or_eq
- str_shorter_than_or_eq
- equals_ignore_case
- is_even
- is_odd
- is_positive
- is_negative
- is_zero
- is_int
- is_beween
- is_beween_closed
- is_beween_closed_start
- is_beween_closed_end
- not_
- not_strict
- has_key
- has_value
- is_in_interval
- is_in_open_interval
- contains
- any_of
- all_of
- none_of

The predicates provided fall into one of two categories:
- functions - can be applied directly to a value
- function wrappers - take comparison parameters and then can be applied to a value

## Examples

```python
from jstreams import is_blank, is_not_blank, is_zero, is_between, not_

# functions
is_blank("test") # returns False
is_zero(0) # returns True

# function wrappers
is_between(1,10)(5) # First call generates the wraper, that can then be used for the value comparison
# reusing a function wrapper
isBetween1And10 = is_between(1, 10)
isBetween1And10(5) # Returns True
isBetween1And10(20) # Returns False

not_(is_blank)("test") # Returns True. The not_ predicate negates the given predicate, in this case isBlank, then applies it to the given value "test"

# Usage with Opt and Stream
Stream([2, 4, 5, 20, 40]).filter(is_between(0, 10)).to_list() # Results in [2, 4, 5], since the rest of the items are filtered out
# Usage of not with Opt and Stream
Stream(["", "", "", "test"]).filter(not_(is_blank)).to_list() # Results in ["test"] since the rest of the items are blank
# this is equivalent to 
Stream(["", "", "", "test"]).filter(is_not_blank).to_list() # isNotBlank is another predefined predicate that uses not_(isBlank) in its actual implementation
# Check if a stream contains the value 0
Stream([1, 2, 4, 0, 5]).any_match(is_zero) # Returns True, since 0 exists in the stream
```
