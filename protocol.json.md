# Protocol.json

```
forms = [];
```

Forms map variables defined in the registry to components.
For example, a text variable might be mapped to an input component, and
a categorical variable could be mapped to a toggle box, or a checkbox.

```
data = {};
```

The data key holds external data to be used within the app.

```
variableRegistry.node[NODE_TYPE].displayVariable;
```

Used to tell network canvas which variable to use for the visual representation of the node. Should default to the first variable of type 'text' if not provided.

```
forms[NODE_TYPE] = { /* form definition */ };
```

By default, an interface will look for a form with the same name as the object type.

```
forms[NODE_TYPE].fields[].variable = 'firstName';
```

These variables are assumed to be children of the object type that is being created.

```
forms[NODE_TYPE].fields[].value = "return new Date().toString();";
```

This is intended as an example of a hidden field that has a value set when the form is shown. Will this work?

```
stages[].prompts[].filter = "return operator.or([\nselect.edge({ type: 'friend' }),\nselect.alter({ type: 'person', attribute: 'age', operator: 'GREATER_THAN', value: 29 })]);",
```

filter nodes by these criteria.

```
stages[].prompts[].disabled = "return operator.or([\nselect.edge({ type: 'friend' }),\nselect.alter({ type: 'person', attribute: 'age', operator: 'LESS_THAN', value: 29 })]);",
```

put nodes matched here into the disabled state.
