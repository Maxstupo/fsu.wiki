# Format Templates
The format template is a very powerful and useful construct within fsu. It's used in many [[processors]] to provide dynamic generation of text, and provides access to both global and item properties. Learn more about properties [[here|properties]].

Fundamentally a format template is a piece of text with placeholders that will be replaced with an actual value (similar to [String interpolation](https://en.wikipedia.org/wiki/String_interpolation))


### Syntax
Placeholders are defined with the following pattern:

`?{<property_name>}`

The question mark symbol can be a `@` symbol indicating an item property, or a `$` symbol to indicate a global property.


**Examples**

* `The filename is @{filename}`
* `The filesize is @{size}`
* `The average duration is ${avg_duration}`

#### Unit Conversion
Additionally, a format specifier can be used with a placeholder to convert one format to another, only select property types support this feature. View the [[supported properties list|Properties#property-providers]] to see if a property supports unit conversion.

Use a colon followed by a format abbreviation after the property name.

**Examples**

* `The filename is @{duration:M}`
* `The filesize is @{size:MB}`

#### Supported Abbreviations
TBA - [[UnitsNet|https://github.com/angularsen/UnitsNet]]

#### Decimal Places
You can specify the number of decimal places for numeric properties. Depending on if the property has a unit conversion abbreviation the syntax slightly changes. View the below examples to get an idea.

Using a negative number, whole numbers won't be displayed with the fractional part (eg. 2.00 will be displayed as 2, instead of 2.00)

**Examples**
* `The filesize is @{size:2}`
* `The filesize is @{size:GB,4}`
* `The filesize is @{size:8,TB}`


#### Leading Zeros
You can specify the number of leading zeros for numeric properties. Place the number before the property name.

**Examples**
* `The index is: @{2:index}`
* `The index is @{3:index}`