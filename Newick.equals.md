_Check if two trees are equal_

public static method

```js
Newick.equals(tree1, tree2)
```
* _tree1_, _tree2_ - Newick instanse

Returns boolean true or false

```js
var tree1 = Newick.parse('(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F');
var tree2 = Newick.parse('(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F');

Newick.equals(tree1, tree2); // true;

tree2 = Newick.parse('(A:0.11,B:0.22,(C:0.33,D:0.44)E:0.55)F');

Newick.equals(tree1, tree2); // false
```