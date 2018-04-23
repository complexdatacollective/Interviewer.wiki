## Premise

Our goal is to define a language that can express complex logic-based statements ('queries') to be evaluated against a network. We must be able to generate these queries programmatically. 

The queries should be able to perform simple tests, such as the presence or absence of node or edge properties. 

They should also be able to perform more complex tests that depend on network traversal. For example "number of nodes at the end of an edge of type X from ego, where property Y is greater than Z is greater than zero". Real world example: "Show this stage if number of ego sex partners with HIV status equals positive is greater than zero". 

We have accomplished these goals by developing a system of sub-queries built on three fundamental units (ego, edge, and alter) and eight operators. These subqueries are chained in an additive fashion to progressively filter the network (using `query.and` or `query.or`). Crucially, the subqueries themselves can be expressed in simple JavaScript object format. Network Canvas and Architect will recognize queries in this format, and automatically know how to evaluate them.

If more complex logic is required (for example where the evaluation of the subqueries should not be additive), a custom query can be written in vanilla JavaScript, which may use the same building blocks as built in querying.

Implementation: https://github.com/codaco/Architect/blob/master/src/utils/query.js

[Skip logic](https://github.com/codaco/Network-Canvas/wiki/Skip-Logic) is an example of a network query.

## Sub-queries

There are three building blocks available for a sub-query: ego, alter, and edge.
- `query.egoRule` operates only on the node representing the participant  
- `query.alterRule` operates only on nodes elicited by ego  
- `query.edgeRule` operates only on edges*  

\* Filtering the results from edge subqueries will also filter nodes. That is, no isolates will be created by an edge query - if a node will become an isolate after an edge sub-query, it will not be returned.

Eight operators available for each building block: 
- `GREATER_THAN`
- `LESS_THAN`
- `GREATER_THAN_OR_EQUAL`
- `LESS_THAN_OR_EQUAL`
- `EXACTLY`
- `NOT`
- `EXISTS`
- `NOT_EXISTS`

Thus, a query could be constructed like so: 

``` JavaScript
const _ = require('lodash');
const query = require('./query.js');
const network = require('./network.json');

const method = `
return query.and([
  query.edgeRule({ type: 'friend' }),
  query.alterRule({ type: 'person', attribute: 'age', operator: 'GREATER_THAN', value: 29 }),
]);
`;

const functionize = (method) => {
  return new Function('query', `${method}`)(query);
}

const filter = functionize(method);
const result = filter(network);

console.log(result);
```