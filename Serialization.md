# JSON Serialization and Deserialization

The `serialize.py` module provides a suite of decorators and helper functions to facilitate the conversion of Python objects to and from JSON-compatible dictionary representations. It aims to simplify common serialization tasks, handle nested objects, manage type conversions, and allow for customization through aliases, custom serializers/deserializers, and hooks.

# Core Concepts

*   **`@json_serializable` / `@json_standard_serializable`**: Class decorators that automatically add `to_dict()` and `from_dict()` methods to your classes.
*   **`to_dict()`**: Converts an instance of a decorated class into a dictionary. It handles nested serializable objects, common types like `datetime`, `UUID`, `Enum`, and collections.
*   **`from_dict()`**: A class method that reconstructs an instance of the decorated class from a dictionary, using type hints for deserialization.
*   **Type Handling**: The system attempts to deserialize values based on Python type hints. Special handling is included for `datetime`, `date`, `UUID`, `Enum`, `Optional`, `Union`, `list`, `tuple`, and `dict`.
*   **Customization**: Offers options to ignore unknown fields, use aliases for attribute names, omit `None` values, provide custom serialization/deserialization logic for specific fields, and run post-deserialization hooks.
*   **Name Translation**: `@json_standard_serializable` automatically translates between Python's `snake_case` and JSON's `camelCase` for field names.

# `SerializableObject` Protocol

A `typing.Protocol` that can be used for type hinting to indicate objects that are expected to have `to_dict()` and `from_dict()` methods, as provided by the `@json_serializable` decorator.

*   **`to_dict(self) -> dict[str, Any]`**: Method to serialize the object to a dictionary.
*   **`from_dict(cls: type[_T_co], data: dict[str, Any]) -> _T_co`**: Class method to deserialize a dictionary into an instance of the class.

```python
from jstreams.serialize import SerializableObject, json_serializable
from typing import TypeVar

_T_co = TypeVar("_T_co", covariant=True)

@json_serializable()
class MyData(SerializableObject[_T_co]): # Implement the protocol
    value: int

    def __init__(self, value: int = 0): # Default for demonstration
        self.value = value

# my_data_instance = MyData.from_dict({"value": 10})
# data_dict = my_data_instance.to_dict()
```

# Decorators

## `@json_serializable(...)`

A class decorator that equips a class with `to_dict()` and `from_dict(cls, data)` methods, enabling easy serialization to and deserialization from dictionaries.

*   **`ignore_unknown_fields (bool, optional)`**: If `True` (default), fields present in the input dictionary but not defined in the class will be ignored during deserialization. If `False`, an attempt will be made to set them as attributes (which might fail if the class uses `__slots__` without them).
*   **`aliases (Optional[dict[str, str]], optional)`**: A dictionary mapping class attribute names (keys) to their desired names in the serialized dictionary (values). E.g., `{"internal_name": "externalName"}`. Defaults to `None`.
*   **`omit_none (bool, optional)`**: If `True`, attributes with a value of `None` will be excluded from the dictionary returned by `to_dict()`. Defaults to `False`.
*   **`custom_serializers (Optional[dict[str, Callable[[Any], Any]]], optional)`**: A dictionary mapping attribute names to functions. Each function takes the attribute's value and should return its serialized form. Defaults to `None`.
*   **`custom_deserializers (Optional[dict[str, Callable[[Any], Any]]], optional)`**: A dictionary mapping attribute names (as they appear in the input dictionary after aliasing) to functions. Each function takes the value from the dictionary and should return the deserialized attribute value. Defaults to `None`.
*   **`post_deserialize_hook_name (Optional[str], optional)`**: The name of a method (taking no arguments other than `self`) on the decorated class to be called after an instance has been successfully deserialized by `from_dict()`. Defaults to `__post_deserialize__`.
*   **`translate_snake_to_camel (bool, optional)`**: If `True`, attribute names in `snake_case` will be converted to `camelCase` during serialization by `to_dict()`, and `camelCase` keys in the input dictionary will be converted to `snake_case` during deserialization by `from_dict()`. Defaults to `False`.

**Returns**: `Callable[[type[_T]], type[_T]]` - The decorator function that modifies the class.

```python
from jstreams.serialize import json_serializable
from typing import Optional, List
from datetime import datetime

def complex_serializer(data_list: List[int]) -> str:
    return ",".join(map(str, data_list))

def complex_deserializer(data_str: str) -> List[int]:
    return [int(x) for x in data_str.split(",")]

@json_serializable(
    aliases={"user_id": "userId", "creation_timestamp": "createdTs"},
    omit_none=True,
    custom_serializers={"complex_data": complex_serializer},
    custom_deserializers={"complex_data": complex_deserializer},
    post_deserialize_hook_name="on_load"
)
class UserProfile:
    user_id: str
    display_name: str
    creation_timestamp: datetime
    complex_data: List[int]
    bio: Optional[str] = None
    _internal_field: str # Will be ignored by serialization

    def __init__(self, user_id: str = "", display_name: str = "", # Defaults for example
                 creation_timestamp: Optional[datetime] = None,
                 complex_data: Optional[List[int]] = None,
                 bio: Optional[str] = None):
        self.user_id = user_id
        self.display_name = display_name
        self.creation_timestamp = creation_timestamp or datetime.now()
        self.complex_data = complex_data or []
        self.bio = bio
        self._internal_field = "secret"
        print(f"UserProfile {self.user_id} __init__")


    def on_load(self):
        print(f"UserProfile {self.user_id} loaded and on_load hook called!")

# Serialization
now = datetime.now()
profile = UserProfile("u123", "Cristi", now, [1,2,3])
profile_dict = profile.to_dict()
print(f"Serialized: {profile_dict}")
# Expected: {'userId': 'u123', 'displayName': 'Cristi', 'createdTs': now.isoformat(), 'complexData': '1,2,3'}
# 'bio' is omitted because it's None. '_internal_field' is omitted.

# Deserialization
data_from_api = {
    "userId": "u456",
    "displayName": "Ana",
    "createdTs": "2023-01-01T12:00:00",
    "complexData": "10,20,30",
    "bio": "Loves Python",
    "unknownField": "some value" # Ignored by default
}
loaded_profile = UserProfile.from_dict(data_from_api)
print(f"Deserialized: ID={loaded_profile.user_id}, Name={loaded_profile.display_name}, Bio={loaded_profile.bio}, Complex={loaded_profile.complex_data}")
# Expected: UserProfile u456 __init__ (from __new__ via from_dict)
#           UserProfile u456 loaded and on_load hook called!
#           Deserialized: ID=u456, Name=Ana, Bio=Loves Python, Complex=[10, 20, 30]
#           loaded_profile.creation_timestamp will be datetime(2023, 1, 1, 12, 0, 0)
```

## `@json_standard_serializable(...)`

An alias for `@json_serializable` with the `translate_snake_to_camel` option preset to `True`. This is convenient for working with APIs or data formats that conventionally use `camelCase` for keys, while Python code typically uses `snake_case` for attribute names.

All other arguments are the same as `@json_serializable`.

*   **Returns**: `Callable[[type[_T]], type[_T]]` - The decorator function.

```python
from jstreams.serialize import json_standard_serializable
from typing import Optional
from datetime import date

@json_standard_serializable(omit_none=True)
class ProductOrder:
    order_id: str
    item_count: int
    order_date: date
    customer_notes: Optional[str]

    def __init__(self, order_id: str = "", item_count: int = 0, order_date: Optional[date] = None):
        self.order_id = order_id
        self.item_count = item_count
        self.order_date = order_date or date.today()
        self.customer_notes = None # Example of an omitted field
        print(f"ProductOrder {self.order_id} __init__")


# Serialization
order = ProductOrder("ord789", 5, date(2023, 3, 15))
order_dict = order.to_dict()
print(f"Serialized (standard): {order_dict}")
# Expected: {'orderId': 'ord789', 'itemCount': 5, 'orderDate': '2023-03-15'}
# 'customerNotes' is omitted.

# Deserialization
data_from_camel_case_api = {
    "orderId": "ord001",
    "itemCount": 2,
    "orderDate": "2023-04-01"
}
loaded_order = ProductOrder.from_dict(data_from_camel_case_api)
print(f"Deserialized (standard): ID={loaded_order.order_id}, Count={loaded_order.item_count}, Date={loaded_order.order_date}")
# Expected: ProductOrder ord001 __init__
#           Deserialized (standard): ID=ord001, Count=2, Date=2023-04-01
```

# Helper Functions

## `json_serialize(obj: Any) -> dict[str, Any]`

A convenience function to serialize an object that has a `to_dict()` method (typically an instance of a class decorated with `@json_serializable` or `@json_standard_serializable`).

*   **`obj (Any)`**: The object to serialize. Must have a `to_dict()` method.
*   **Returns**: `dict[str, Any]` - The dictionary representation of the object.
*   **Raises**: `TypeError` if the object does not have a `to_dict()` method.

```python
from jstreams.serialize import json_serializable, json_serialize

@json_serializable()
class Item:
    name: str
    quantity: int

    def __init__(self, name: str = "", quantity: int = 0):
        self.name = name
        self.quantity = quantity

item_instance = Item("Gadget", 3)
serialized_item = json_serialize(item_instance)
print(f"json_serialize output: {serialized_item}")
# Output: json_serialize output: {'name': 'Gadget', 'quantity': 3}
```

## `json_serialize_list(obj_list: list[Any]) -> list[dict[str, Any]]`

A convenience function to serialize a list of objects, where each object is expected to have a `to_dict()` method.

*   **`obj_list (list[Any])`**: The list of objects to serialize. Each object must have a `to_dict()` method.
*   **Returns**: `list[dict[str, Any]]` - A list of dictionaries, where each dictionary is the serialized form of an object from the input list.
*   **Raises**: `TypeError` if any object in the list does not have a `to_dict()` method.

```python
from jstreams.serialize import json_serializable, json_serialize_list

@json_serializable()
class Part:
    part_id: str
    def __init__(self, part_id: str = ""): self.part_id = part_id

parts = [Part("p1"), Part("p2")]
serialized_parts = json_serialize_list(parts)
print(f"json_serialize_list output: {serialized_parts}")
# Output: json_serialize_list output: [{'part_id': 'p1'}, {'part_id': 'p2'}]
```

## `json_deserialize(class_type: type[_T], data: dict[str, Any]) -> _T`

A convenience function to deserialize a dictionary into an instance of `class_type`. The `class_type` must have a `from_dict(cls, data)` class method (typically provided by `@json_serializable` or `@json_standard_serializable`).

*   **`class_type (type[_T])`**: The class to instantiate and populate.
*   **`data (dict[str, Any])`**: The dictionary containing the data for deserialization.
*   **Returns**: `_T` - An instance of `class_type` populated with data from the dictionary.
*   **Raises**: `TypeError` if `class_type` does not have a `from_dict` method or if `data` is not a dictionary.

```python
from jstreams.serialize import json_serializable, json_deserialize

@json_serializable()
class Config:
    setting: str
    value: int
    def __init__(self, setting: str = "", value: int = 0):
        self.setting = setting
        self.value = value

config_data = {"setting": "timeout", "value": 3000}
config_instance = json_deserialize(Config, config_data)
print(f"json_deserialize output: Setting={config_instance.setting}, Value={config_instance.value}")
# Output: json_deserialize output: Setting=timeout, Value=3000
```

## `json_deserialize_list(class_type: type[_T], data: list[dict[str, Any]]) -> list[_T]`

A convenience function to deserialize a list of dictionaries into a list of instances of `class_type`.

*   **`class_type (type[_T])`**: The class to instantiate for each dictionary in the list.
*   **`data (list[dict[str, Any]])`**: The list of dictionaries to deserialize.
*   **Returns**: `list[_T]` - A list of instances of `class_type`.
*   **Raises**: `TypeError` if `class_type` does not have a `from_dict` method or if any item in `data` is not a dictionary.

```python
from jstreams.serialize import json_serializable, json_deserialize_list

@json_serializable()
class Tag:
    name: str
    def __init__(self, name: str = ""): self.name = name

tags_data = [{"name": "python"}, {"name": "serialization"}]
tags_list = json_deserialize_list(Tag, tags_data)
for tag in tags_list:
    print(f"Deserialized Tag: {tag.name}")
# Output:
# Deserialized Tag: python
# Deserialized Tag: serialization
```

## `@json_serialize_return()`

A decorator factory that modifies a function or method to automatically serialize its return value using `json_serialize`. The decorated function's original return value must be an object serializable by `json_serialize` (i.e., it should have a `to_dict()` method).

*   **Returns**: `Callable[[Callable[P, R]], Callable[P, dict[str, Any]]]` - The decorator.

```python
from jstreams.serialize import json_serializable, json_serialize_return

@json_serializable()
class UserDTO:
    user_id: str
    username: str
    def __init__(self, user_id: str = "", username: str = ""):
        self.user_id = user_id
        self.username = username

@json_serialize_return()
def get_user_dto(uid: str) -> UserDTO: # Original return type is UserDTO
    return UserDTO(uid, f"User_{uid}")

user_dict = get_user_dto("007") # Return type is now dict[str, Any]
print(f"Serialized DTO: {user_dict}")
# Output: Serialized DTO: {'user_id': '007', 'username': 'User_007'}
```

## `@json_serialize_return_list()`

A decorator factory that modifies a function or method to automatically serialize a list of objects returned by it. Each object in the list is serialized using `json_serialize`. The decorated function's original return value must be a list of serializable objects.

*   **Returns**: `Callable[[Callable[P, list[R]]], Callable[P, list[dict[str, Any]]]]` - The decorator.

```python
from jstreams.serialize import json_serializable, json_serialize_return_list

@json_serializable()
class ItemDTO:
    item_id: int
    name: str
    def __init__(self, item_id: int = 0, name: str = ""):
        self.item_id = item_id
        self.name = name

@json_serialize_return_list()
def get_item_dtos() -> list[ItemDTO]: # Original return type is list[ItemDTO]
    return [ItemDTO(1, "Apple"), ItemDTO(2, "Banana")]

items_dict_list = get_item_dtos() # Return type is now list[dict[str, Any]]
print(f"Serialized DTO list: {items_dict_list}")
# Output: Serialized DTO list: [{'item_id': 1, 'name': 'Apple'}, {'item_id': 2, 'name': 'Banana'}]
```