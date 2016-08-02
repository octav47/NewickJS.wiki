_Returns a root of the tree_

private

```js
getRoot(s)
```
* _s_ - string or parsed object

```js
var tree = Newick.parse('(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F');
tree = getRoot(tree);
```

Returns string (root name)

```js
'F'
```