The following input types may be used as the value for a [[form field component|protocol.json#forms]].

- `Text`
- `Checkbox`
- `CheckboxGroup`
- `Toggle`
- `ToggleButtonGroup`
- `RadioGroup`
- `hidden`
- `NumberInput` (not implemented)
- `NumberCounter` (not implemented)
- `NumberWheel` (not implemented)
- `Date` (not implemented)
- `RangeSlider` (not implemented)

For example:

```json
{
  "forms": {
    "personForm": {
      "fields": [
        {
          "variable": "name",
          "component": "Text"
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
