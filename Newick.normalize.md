_Returns normalized tree in [0; 1]_

```js
import { NewickTools } from 'newick'

NewickTools.normalize(tree)
```
* _tree_ - string or parsed object

```js
var tree = NewickTools.parse('(A:5,B:20)F;');
var normalizedTree = NewickTools.normalize(tree)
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