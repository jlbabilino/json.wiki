Unlike JSON parsing, JSON exporting does not have a class in this library associated with it. The methods for exporting are contained in the JSON structure classes (like `JSONObject`, `JSONNumber`, etc.). To export a `JSONEntry`, use the `toJSONText()` family of methods, and to export a `JSON`, use the `exportJSON()` family of methods.

# Exporting Basics
JSON can be exported both with formatting, or default options can be used. Format options are indicated with an encoded `int` value, which is explained further in the next section.

## Exporting with Custom Formatting
### `JSON`
A `JSON` can be exported using the `exportJSON()` methods. The zero-argument method uses the default format code, `JSONFormat.DEFAULT_FORMAT_CODE`. Custom settings can be used with the single `int` argument method.
### `JSONEntry`
A `JSONEntry` can be exported using the `toJSONText()` methods. There are three methods, but only the `toJSONText()` and `toJSONText(int) method should be used. The zero-argument method uses the default format code, and the single `int` argument method accepts custom settings.


# Formatting
The string data generated from exporting can be formatted with an binary encoded `int` value that stores formatting options in certain bits that can be obtained through a [bit mask](https://en.wikipedia.org/wiki/Mask_(computing)). `JSONFormat` is the helper class that generates and interprets these `int` format codes for both the user and the internal exporting methods.
## Format Options
These are all the currently modifiable format options when exporting JSON. Each option has a set of bits in the `int` format code, indicated by a `1` in the "Bit Mask" bullet of each listed option.

### Number of Indent Spaces
* Indicates the number of spaces or tabs (depending on the "Use Tabs" setting) used in indentations in JSON, which usually occur with arrays and objects.
* The method `indentSpacesCount()` gives an `int` from `0` to `16`.
* Bit Mask: `000001111`
* These four least significant bits indicate the number of tabs. It is a four-bit number from zero to sixteen.

### Use Tabs
* A boolean value that indicates whether spaces or tabs should be used in indentations.
* The method `useTabs()` returns a `boolean` value. If `true`, the exported JSON will use tabs in place of spaces, otherwise the exported JSON will use spaces.
* Bit Mask: `000010000`
* If this bit is `0`, spaces are used, and if `1`, tabs are used.

### Array Newline Per Item
* A boolean value that indicates whether a line break should be inserted between each item in a JSON array. If line breaks are not inserted between each item, all items will be placed on the same line. The one exception to this is if there is an item in the array that has line breaks inside of it, they will not necessarily be on the same line.
* The method `arrayNewlinePerItem()` returns a `boolean` value. If `true`, exported JSON arrays will use insert line breaks between each item, otherwise each item will be placed on the same line.

### Array Begin on Newline
* 
`JSONEntry` and `JSON` both have zero-argument export methods that use the default formatting options, which are accessible by 