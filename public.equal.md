_Checks if tree is equal to another tree_

public method

```js
tree.equal(anotherTree);
```
* _anotherTree_ - Newick instance

Returns boolean true or false

```js
var tree = new Newick('(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F');
var anotherTree = new Newick('(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F');

tree.equal(anotherTree); // true

anotherTree = new Newick('(A:0.11,B:0.22,(C:0.33,D:0.44)E:0.55)F');
tree.equal(anotherTree); // false
```


