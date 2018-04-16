_Iterates tree's nodes and applies callback for each node_

_Alias for NewickTools.dfs(tree, callback)_

public static method

```js
import { NewickTools } from 'newick'

NewickTools.map(tree, callback)
```
* _tree_ - string or parsed object
* _callback_ - function (node)

```js
var tree = NewickTools.parse('(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F');
var mappedTree = NewickTools.map(tree, function (e) {
  e *= 10;
  e.name += ' mapped';
  return e;
});
```

Returns object

```js
{
    name: "F mapped",
    branchset: [
    {
        name: "A mapped",
        length: 1
    },
    {
        name: "B mapped",
        length: 2
    },
    {
        name: "E mapped",
        length: 5,
        branchset: [
        {
            name: "C mapped",
            length: 3
        },
        {
            name: "D mapped",
            length: 4
        }]
    }]
}
```


