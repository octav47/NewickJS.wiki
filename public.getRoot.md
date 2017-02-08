_Returns a root of the tree_

public method

```js
var root = newick.getRoot();
```

```js
var tree = new Newick('(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F');
var root = newick.getRoot();
```

Returns string (root name)

```js
'F'
```