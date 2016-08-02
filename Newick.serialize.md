_Serializes tree_

public static method

```js
Newick.serialize(tree)
```
* _tree_ - string or parsed object

```js
var tree = Newick.parse('(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F');
var serializedTree = Newick.serialize(tree)
```

Returns string

```js
'(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F;'
```


