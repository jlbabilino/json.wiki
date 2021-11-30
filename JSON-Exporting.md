Unlike JSON parsing, JSON exporting does not have a class in this library associated with it. The methods for exporting are contained in the JSON structure classes (like `JSONObject`, `JSONNumber`, etc.). To export a `JSONEntry`, use the `toJSONText()` family of methods, and to export a `JSON`, use the `exportJSON()` family of methods.

## Formatting
The string data generated from exporting can be formatted with an binary encoded `int` value that stores formatting options in certain bits that can be obtained through a [bit mask](https://en.wikipedia.org/wiki/Mask_(computing)). `JSONFormat` is the helper class that generates and interprets these `int` format codes for both the user and the internal exporting methods.
### Bits

The LSB


`JSONEntry` and `JSON` both have zero-argument export methods that use the default formatting options, which are accessible by 