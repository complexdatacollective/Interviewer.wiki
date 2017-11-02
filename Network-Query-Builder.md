## Ego

## Alter

## Edge


``` JavaScript
const _ = require('lodash');
const query = require('./query.js');
const network = require('./network.json');

const method = `
return query.or([
  query.edges({ type: 'friend' }),
  query.alter({ type: 'person', attribute: 'age', operator: 'gt', value: 29 }),
]);
`;

const functionize = (method) => {
  return new Function('query', `${method}`)(query);
}

const filter = functionize(method);
const result = filter(network);

console.log(result);
```


``` JavaScript
return operator.or([
  select.edge({ type: 'friend' }),
  select.alter({ type: 'person', attribute: 'age', operator: 'GREATER_THAN', value: 29 }),
]);
```