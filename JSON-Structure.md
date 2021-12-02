This library contains several classes to represent data structures in JSON. It is important to be familiar with these objects to better understand the functional aspects of this library.

# JSON Entry
As explained in the previous page, JSON is structured recursively. A `JSONEntry` object is used to hold one of the six types of JSON structures (as enumerated by `JSONEntry.JSONType`) that can be nested together. `JSONEntry` is an abstract class with subtypes `JSONObject`, `JSONArray`, `JSONBoolean`, `JSONNumber`, `JSONString`, `JSONNull`. These types are immutable and should never be constructed by the user, as [Parsing](https://github.com/jlbabilino/json/wiki/JSON-Parsing) or [Serialization](https://github.com/jlbabilino/json/wiki/JSON-Serialization) should be used to create JSON data. Here are summaries of each type of JSON Entry:

## JSON Object
JSON objects are stored in this library with `JSONObject`. They consist of a Java `Map` with `String` keys, and `JSONEntry` values. This map cannot be accessed directly (to preserve immutability), but values can be accessed with their respective keys through the `get(String)` method. The methods `containsKey(String)`, `isEmpty()`, and `size()` are helpful to avoid exceptions and for iteration.

## JSON Array
JSON arrays are stored in this library with `JSONArray`. They consist of a Java array of `JSONEntry`. The array cannot be accessed directly (again, to preserve immutability), but values can be accessed with the `get(int)` method. The length of the array can be retrieved through the `length()` method. `JSONArray` is `Iterable`, so it can be used as a target in a for-each loop.

## JSON Boolean
JSON boolean values are stored in this library with `JSONBoolean`. Java primitive `boolean` values are an exact analog to JSON boolean values, so `JSONBoolean` stores a `boolean` value which can be accessed through the `getBoolean() method.

## JSON Number
JSON numbers are stored in this library with `JSONNumber`. Numbers in JSON are the same as numbers in JavaScript, which does not have multiple data types for numbers. The best analog of a number in JavaScript is `java.lang.Number`, which stores any numeric value. Parsing automatically determines which of four Java `Number` types should be used: `Integer`, `Double`, `BigInteger`, or `BigDecimal`. This number can be accessed with the `getNumber()` method.

## JSON String
JSON strings are stored in this library with `JSONString`. The unescaped string (not modified since serialization) can be accessed through the `getString()` method.

## JSON Null
All null values in JSON are identical and contain no information. Therefore, it is much simpler to represent all null values with one Java object that can be shared. This allows for checking of null values by using the `==` operator, along with the `isNull()` method. This universal `null` object is statically accessible with `JSONNull.NULL`.

# JSON Root
There is exactly one root JSON entry that starts at the beginning of the text. A `JSON` object represents an entire JSON file by holding exactly one root `JSONEntry`. This root entry can be accessed through the `getRoot()` method. These objects are created with [Serialization](https://github.com/jlbabilino/json/wiki/JSON-Serialization), and they can be exported to text using [Exporting](https://github.com/jlbabilino/json/wiki/JSON-Exporting).