The following input types may be used as the value for a [[form field component|protocol.json#forms]].

- `TextInput`
- `NumberInput`
- `NumberCounter` (not implemented)
- `NumberWheel` (not implemented)
- `Date` (not implemented)
- `Checkbox`
- `Toggle`
- `ToggleButton`
- `RadioGroup`
- `RangeSlider` (not implemented)
- `CheckboxGroup`
- `ToggleGroup`
- `ToggleButtonGroup`
- `hidden`

For example:

```json
{
  "forms": {
    "personForm": {
      "fields": [
        {
          "variable": "name",
          "component": "TextInput"
        },
        {
          "variable": "isFriend",
          "component": "Checkbox"
        }
      ]
    }
  }
}
```
