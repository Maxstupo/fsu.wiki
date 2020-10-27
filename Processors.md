# Processors

**IO**
  * [Print](#Print)
  * [Transform](#Transform)
  * [Extract](#Extract)

**Filtering / Sorting**
  * [Glob](#Glob)
  * [Filter](#Filter)
  * [Sort](#Sort)

**File Operations** 
  * [Scan](#Scan)
  * [In](#In)
  * [Out](#Out)
  * [Copy](#Copy)
  * [Move](#Move)
  * [Rename](#Rename)
  * [Delete](#Delete)
  * [MkDir](#MkDir)
 
**Aggregating**
  * [Min](#Min)
  * [Max](#Max)
  * [Avg](#Avg)
  * [Sum](#Sum)

**Special / Misc**
  * [Eval](#Eval)
  * [Exec](#Exec)
  * [Index](#Index)

## Print
Prints all input items to the console window. Supports coloured text and outputting items in a tabular format. Input items are passed to the output stream untouched.

**Syntax**: `print [<delimiter>]`<br>
**Arguments**:
  - `[<delimiter>]`: An optional character indicating the delimiter for creating the columns. Excluding this argument will cause the items to be   printed out normally.

### Tabular Output
Specifying a delimiter argument will cause the print processor to output the items in a tabular format, splitting each item into columns based on the provided delimiter. Columns will be auto-generated based off the first item in the stream.

### Colouring
Colouring can be achieved using the in-text `&<b><f>;` pattern. `<b>` is the background colour, and `<f>` is the foreground colour, both represented as a hex digit.

Colour codes use a stacking system, allowing colour codes to be added and removed at ease. Replace the hex digit with a `^` symbol to remove the previously added background or foreground colour.

Using a hyphen (`-`) in-place of the hex digit or `^` symbol, allows that background/foreground colour to be skipped. This is useful for only setting one colour.  
E.g. `"&-a;Hello&-^; World"` - This example will set `Hello` to have green text, after which it will revert to the previous foreground colour.

#### Codes
The codes are based off the [System.ConsoleColor](https://docs.microsoft.com/en-us/dotnet/api/system.consolecolor?view=netframework-4.7.2) enum.

| Code | Colour      | 
|------|-------------|
| 0    | Black       |         
| 1    | DarkBlue    |         
| 2    | DarkGreen   |         
| 3    | DarkCyan    |         
| 4    | DarkRed     |         
| 5    | DarkMagenta |         
| 6    | DarkYellow  |       
| 7    | Gray        |       
| 8    | DarkGray    |     
| 9    | Blue        |     
| a    | Green       |  
| b    | Cyan        |
| c    | Red         |
| d    | Magenta     |
| e    | Yellow      |
| f    | White       |

---
## Transform
Transforms each item in the stream into another format, using a [[format template|format templates]].

**Syntax**: `transform <format_template>`<br>
**Arguments**:
  - `<format_template>`: A required [[format template|format templates]] string.

---
## Scan
Scans the file system for files or directories. Expects input items to be directory file paths. If an input item doesn't exist as a directory it will be ignored. Outputs all discovered files or directories as absolute file paths.

**Syntax**: `scan (files|dir|dirs|directories) [(top)]`<br>
**Arguments**:
  - `(files|dir|dirs|directories)`: A required constant, indicating the mode of operation. Scanning files or directories?.
  - `[(top)]`: A optional constant to only scan the top level directory.

**Examples**:
  - `scan files`
  - `scan dirs`
  - `scan files top`

---
## Glob
Filters out all input items that don't match the given globbing pattern. Currently, case-insensitive and doesn't match full path. Powered by the [Glob library](https://github.com/kthompson/glob).

**Syntax**: `glob <pattern>`<br>
**Arguments**:
  - `<pattern>`: A required globbing pattern.

**Supported Pattern Expressions**
| Pattern   | Description                                                                    |
|-----------|--------------------------------------------------------------------------------|
| *         | Matches any number of characters including none, excluding directory separator |
| ?         | Matches a single character                                                     |
| [abc]     | Matches one character in the brackets                                          |
| [!abc]    | Matches any character not in the brackets                                      |
| **        | Match zero or more directories                                                 |
| {abc,123} | Comma delimited set of literals, matched 'abc' or '123'                        |

**Examples**
- `*.txt`: Matches all files with the `txt` extension.
- `*.{png, avi}`: Matches all files with a `png` or `avi` extension.
- `*[sS]??[eE]??.*`: Matches filename patterns like `A video - S01E03.mp4` 

---
## Filter

TBA

---
## In
Reads all lines from a given file, and appends them to the output stream. Expects UTF8 encoding. Input items are passed to the output stream untouched.

**Syntax**: `in <filepath>`<br>
**Arguments**:
  - `<filepath>`: The required filepath. If the filepath doesn't exist, the processor does nothing.

---
## Out
Outputs all input items to a file using UTF8 encoding. Each item will be on a new line. Input items are passed to the output stream untouched.

**Syntax**: `out <filepath>`<br>
**Arguments**:
  - `<filepath>`: The required filepath. The file will be created if it doesn't exist, and if it does it will be overwritten.

---
## Eval
Evaluates the input items with the fsu interpreter. Combine with a [[in|processors#in]] processor to evaluate a text file. 

**Syntax**: `eval [(join|seq)] [(append|replace)]`<br>
**Arguments**:
  - `[(join|seq)]`: Indicates if the processor should join all input items into a single item before evaluating. (Default: seq)
  - `[(append|replace)]`: Indicates if the evaluated items should be merged with the processors input items, or if they should replace them for the processors output. (Default: replace)

---
## Exec
Starts an external application, for each input item. Input items are passed to the output stream untouched.

**Syntax**: `exec <exe_format_template> [<args_format_template>] [(nowindow|no-window)]`<br>
**Arguments**:
  - `<exe_format_template>`: The required [[format template|format templates]] of the filepath to the executable.
  - `[<args_format_template>]`: The optional arguments [[format template|format templates]], if not specified the item value (`value`) will be used.
  - `[(nowindow|no-window)]`: An optional flag, indicating not to display the process window. If not specified a window will be shown.

---
## Sort
Sorts input items based on an item property in ascending or descending order, and outputs a sorted item stream.

**Syntax**: `sort [<item_property>] [(asc|desc)]`<br>
**Arguments**:
  - `[<item_property>]`: The item property to sort on, if not specified `filesize` is used.
  - `[(asc|desc)]`: The optional sorting method, ascending or descending, if not specified `asc` is used.

---
## Index
Indexes the provided input items with a incrementing integer and sets an item property named `index` with that index value. Safe to call multiple times within the same pipeline chain, previous index properties will be overwritten.

**Syntax**: `index`<br>
**Arguments**: none

**Examples**
- `scan files >> index >> transform "@{index} - @{name}" >> print`

---
## Copy

TBA

---
## Move

TBA

---
## Rename

TBA

---
## Delete

TBA

---
## MkDir
Creates directories for each input item using a format template for the directory path. Nested directories are created if needed.

**Syntax**: `mkdir [<format_template>]`<br>
**Arguments**:
  - `[<format_template>]`: The optional format template, used for the creation of each directory based on the input items. If not specified the item value will be used (`@{value}`).

---
## Min
Finds the minimum value for all input items based on a numeric item property, then sets a [[global property|properties#global-properties]] with the result. If a global property name isn't provided the following naming scheme is used: `min_<aggregationPropertyName>`

**Syntax**: `min <aggregationPropertyName> [<globalPropertyName>]`<br>
**Arguments**:
  - `<aggregationPropertyName>`: The required numeric item property name that will be used for the aggregation.
  - `[<globalPropertyName>]`: The optional name of the global property that will created with the result of this processor.

---
## Max
Finds the maximum value for all input items based on a numeric item property, then sets a [[global property|properties#global-properties]] with the result. If a global property name isn't provided the following naming scheme is used: `max_<aggregationPropertyName>`

**Syntax**: `max <aggregationPropertyName> [<globalPropertyName>]`<br>
**Arguments**:
  - `<aggregationPropertyName>`: The required numeric item property name that will be used for the aggregation.
  - `[<globalPropertyName>]`: The optional name of the global property that will created with the result of this processor.

---
## Avg
Averages all input items based on a numeric item property, then sets a [[global property|properties#global-properties]] with the result. If a global property name isn't provided the following naming scheme is used: `avg_<aggregationPropertyName>`

**Syntax**: `avg <aggregationPropertyName> [<globalPropertyName>]`<br>
**Arguments**:
  - `<aggregationPropertyName>`: The required numeric item property name that will be used for the aggregation.
  - `[<globalPropertyName>]`: The optional name of the global property that will created with the result of this processor.


---
## Sum
Sums all input items based on a numeric item property, then sets a [[global property|properties#global-properties]] with the result. If a global property name isn't provided the following naming scheme is used: `sum_<aggregationPropertyName>`

**Syntax**: `sum <aggregationPropertyName> [<globalPropertyName>]`<br>
**Arguments**:
  - `<aggregationPropertyName>`: The required numeric item property name that will be used for the aggregation.
  - `[<globalPropertyName>]`: The optional name of the global property that will created with the result of this processor.

---
## Extract
Extracts content from each input item, and sets item property with the extracted value(s). Regular expressions are used for the extraction process, capture groups are supported by a index number at the end of the item property name.

**Syntax**: `extract <regex> as <item_property> [(numeric)]`<br>
**Syntax**: `extract <regex> from <src_item_property> as <item_property> [(numeric)]`<br>
**Arguments**:
- `<regex>`: The required regex for extracting content, supports capture groups.
- `<item_property>`: The required item property, in the format `@{...}` that will be used to contain the extracted results. Capture groups can be accessed using an index number on the end of this item property name e.g. `@{ep} => @{ep0}, @{ep1}, etc`.
- `<src_item_property>`: The item property that the extractor will use as the source for extraction. (Defaults: value)
- `[(numeric)]`: The optional constant, if specified will enable casting into numbers (if text can be parsed as a number) allowing for format template rounding and padding.


**Example**:

`File S01E01.mp4`
`File S01E02.mp4`
`File S01E03.mp4`
`File S01E04.mp4`

`extract "S(\d\d)E(\d\d)" from @{name} as @{ep} numeric`

Using the item property `@{ep1}` will get the episode number.