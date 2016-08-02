_Returns nodes data_

public static method

***

```js
Newick.dfs(tree)
```
* _tree_ - string or parsed object

```js
var tree = Newick.parse('(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F');
var data = Newick.dfs(tree);
```

Returns object

```js
{
  A: 0.1,
  B: 0.2,
  C: 0.3,
  D: 0.4,
  E: 0.5
}
```

***

```js
Newick.dfs(tree, nodeCallback)
```
* _tree_ - string or parsed object
* _nodeCallback_ - function (node)

```js
var tree = Newick.parse('(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F');
var data = Newick.dfs(tree, function (e) {
  e.length *= 10;
  return e;
});
```

Returns object

```js
{
  A: 1,
  B: 2,
  C: 3,
  D: 4,
  E: 5
}
```