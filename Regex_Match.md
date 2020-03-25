# **Regex_Match**

```squirrel
function Regex_Match(regex_string, value_string);
```

Matches the given string with the provided regex expression.

### Parameters
* `regex_string` - `string`
* `value_string` - `string`

### Returns
* returns a `bool` - if the regex expression matches the given string, a bool `true` is  returned otherwise `false`

## Example
```squirrel
local matches = Regex_Match("[0-9]", "teststring24325"); //returns true
```