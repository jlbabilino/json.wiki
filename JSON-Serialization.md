JSON Serialization is the process where a Java object is converted to JSON data. Serialization can be used along with parsing, exporting, and deserialization to make a complete file-to-object conversion system that is extremely useful in many applications. The class, `JSONSerializer`, contains static methods that can serialize any Java object. An object goes through several type checks until the appropriate serialization method is determined.

# Serialization Basics
## Serializing an object to a `JSON`
To serialize an object to a `JSON`, invoke `JSONSerializer.serializeJSON(Object)`.

## Serializing an object to a `JSONEntry`
To serialize an object to a `JSONEntry`, invoke `JSONSerializer.serializeJSONEntry(Object)`.

# Serialization Methods
A Java object may be serialized in several ways:
* Null serialization: If the object is {@code null}, it will be serialized as `JSONNull`
* Custom serialization: You can annotate your class with the `JSONSerializable` annotation to mark it for custom serialization. This method allows you to control what fields and methods are serialized and what type of `JSONEntry` the object is serialized to.
* `JSONEntry` serialization: If the object is an instance of `JSONEntry` or `JSON`, then the serialized JSON will contain that JSON data. The JSON will be packed into a `JSON` or unpacked into a `JSONEntry` depending on which serialization method was called.
* Collection serialization: Java Collections will be serialized as JSON arrays by iterating over the entire collection then serializing each item and placing it in the JSON array.
* Map serialization: Java Maps will be serialized as JSON objects. Each entry in the JSON object is collected by iterating over the map, then on each item, invoking `toString()` on the key to be used as the key in the JSON object, and serializing the value to be used for the value in the JSON object.
* Array serialization: Arrays will be serialized to JSON arrays, with each value collected through iteration on the array, then on each item, serializing the item to be placed in the JSON array. Ordering will always be preserved.
* Primative/Wrapper serialization: Java primatives may be serialized to different JSON entry types depending on the type:
    * Java `Boolean` objects (or primatives) are converted to `JSONBoolean` types.
    * Java `Number` objects (or primatives) are converted to `JSONNumber` types.
    * Java `Character` objects (or primatives) are converted to `JSONString` types with strings of length 1 containing the character.
* String serialization: Java strings will be serialized to `JSONString` strings, completely preserving data.
* Automatic serialization: If the serializer is unable to use any of the above methods, it will attempt to automatically serialize the object. This is a good method for simple Java classes. Automatic serialization always serializes to JSON objects. It looks for public methods that have a name with prefix of "get", return anything but `void`, and have zero parameters. It will then get the substring after "get" to use for the key in the JSON object entry, then it will invoke the method and serialize the result for the value. If it finds a method called `get()`, it will serialize the output of that method.