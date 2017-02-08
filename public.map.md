_Iterates tree's nodes and applies callback for each node_

public method

```js
newick.map(callback);
```
* _callback_ - function (node)

```js
var tree = new Newick('(A:0.1,B:0.2,(C:0.3,D:0.4)E:0.5)F');
newick.map(tree, function (e) {
  e *= 10;
  e.name += ' mapped';
  return e;
});
```

Returns nothins, tree data becomes

```js
{
    name: "F mapped",
    branchset: [
    {
        name: "A mapped",
        length: 1
    },
    {
        name: "B mapped",
        length: 2
    },
    {
        name: "E mapped",
        length: 5,
        branchset: [
        {
            name: "C mapped",
            length: 3
        },
        {
            name: "D mapped",
            length: 4
        }]
    }]
}
```


