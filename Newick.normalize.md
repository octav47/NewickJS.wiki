_Returns normalized tree in [0; 1]_

public static method

```js
Newick.normalize(tree)
```
* _tree_ - string or parsed object

```js
var tree = Newick.parse('(A:5,B:20)F;');
var normalizedTree = Newick.normalize(tree)
```

Returns object

```js
{
  name:"F",
  branchset: [
    {name:"A", length: 0.2},
    {name:"B", length: 0.8}
  ]
}
```