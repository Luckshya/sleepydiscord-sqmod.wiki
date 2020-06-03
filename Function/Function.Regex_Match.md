# Description

Matches the given string with the provided regex expression

# Specifications

* **Aliases**:
```D
Regex_Match
```
* **Signature**:
```D
(regex_string, value_string);
```
* **Parameters**:
	* **regex_string** `string` *Regex expression*
	* **value_string** `string` *The string value to match the regex expression with*
* **Return**:
	* `bool` *if the regex expression matches the given string, a bool `true` is returned otherwise `false`*
* **Throws**:
	* None

## Example
```squirrel
local matches = Regex_Match("[0-9]", "teststring24325"); //returns true
```
