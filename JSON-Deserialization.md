JSON Deserialization is the process of converting JSON data to Java objects. It is the counterpart of of [Serialization](https://github.com/jlbabilino/json/wiki/JSON-Serialization) that occurs in the file-to-object conversion. It is the most complex part of the library, since the conversion is lossy. Type information and information for how the JSON should be converted to Java must be provided.

# Deserialization Basics
The class `JSONDeserializer` contains several static methods that can deserialize JSON to Java objects. They have inputs of either `TypeMarker`