_Returns nodes data_

public method

***

```js
var data = newick.dfs();
```

```js
var tree = new Newick('(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F');
var data = newick.dfs();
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
var data = newick.dfs(nodeCallback);
```
* _nodeCallback_ - function (node)

```js
var tree = new Newick('(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F');
var data = newick.dfs(function (e) {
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