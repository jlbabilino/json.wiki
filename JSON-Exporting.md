# Summary
Unlike [Parsing](https://github.com/jlbabilino/json/wiki/JSON-Parsing), Exporting does not have a class in this library associated with it. The methods for exporting are contained in the JSON structure classes (like `JSONObject`, `JSONNumber`, etc.).

# Exporting Basics
JSON can be exported both with formatting, or default options can be used. Format options are indicated with an encoded `int` value, which is explained further in the next section.

## Exporting `JSON`
A `JSON` can be exported using the `exportJSON()` methods. The zero-argument method uses the default format code, `JSONFormat.DEFAULT_FORMAT_CODE`. Custom settings can be used with the single `int` argument method.

## Exporting `JSONEntry`
A `JSONEntry` can be exported using the `toJSONText()` methods. There are three methods, but only the `toJSONText()` and `toJSONText(int)` method should be used. The other method has another `int` parameter for the indentation level, but use of this should be avoided. The zero-argument method uses the default format code, and the single `int` argument method accepts custom settings.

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
* The method `arrayNewlinePerItem()` returns a `boolean` value. If `true`, exported JSON arrays will insert line breaks between each item, otherwise each item will be placed on the same line.
* Bit Mask: `000100000`
* If this bit is `0`, this setting is false, and if `1`, this setting is true.

### Array Begin on Newline
* A boolean value that indicates whether the beginning of a JSON array should be placed on after a line break. This means the opening square bracket `[` will be placed after a line break instead of on the same line where the array begins.
* The method `arrayBeginOnNewline()` returns a `boolean` value. If `true`, exported JSON arrays will be placed on newlines, otherwise the opening of the array will be placed on the line the array begins on.
* Bit Mask: `001000000`
* If this bit is `0`, this setting is false, and if `1`, this setting is true.

### Object Newline Per Item
* A boolean value that indicates whether a line break should be inserted between each item in a JSON object. If line breaks are not inserted between each item, all items will be placed on the same line. The one exception to this is if there is an item in the object that has line breaks inside of it, they will not necessarily be on the same line.
* The method `objectNewlinePerItem()` returns a `boolean` value. If `true`, exported JSON objects will insert line breaks between each item, otherwise each item will be placed on the same line.
* Bit Mask: `010000000`
* If this bit is `0`, this setting is false, and if `1`, this setting is true.

### Object Begin on Newline
* A boolean value that indicates whether the beginning of a JSON object should be placed on after a line break. This means the opening curly brace `{` will be placed after a line break instead of on the same line where the object begins.
* The method `objectBeginOnNewline()` returns a `boolean` value. If `true`, exported JSON objects will be placed on newlines, otherwise the opening of the array will be placed on the line the array begins on.
* Bit Mask: `100000000`
* If this bit is `0`, this setting is false, and if `1`, this setting is true.