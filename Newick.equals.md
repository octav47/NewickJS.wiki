_Check if two trees are equal_

```js
import { NewickTools } from 'newick'

NewickTools.equals(tree1, tree2)
```
* _tree1_, _tree2_ - Newick instanse

Returns boolean true or false

```js
var tree1 = NewickTools.parse('(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F');
var tree2 = NewickTools.parse('(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F');

NewickTools.equals(tree1, tree2); // true;

tree2 = NewickTools.parse('(A:0.11,B:0.22,(C:0.33,D:0.44)E:0.55)F');

NewickTools.equals(tree1, tree2); // false
```