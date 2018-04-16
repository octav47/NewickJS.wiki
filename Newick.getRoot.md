_Returns a root of the tree_

```js
import { NewickTools } from 'newick'

NewickTools.getRoot(s)
```
* _s_ - string on parsed object

```js
var tree = NewickTools.parse('(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F');
var root = NewickTools.getRoot(tree);
```

Returns string (root name)

```js
'F'
```