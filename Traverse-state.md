### Up
```js
var Baobab = require('baobab');

var store = new Baobab({
  first: {
    second: 'yeah'
  }
});

var level2 = tree.select('first', 'second');

var level1 = level2.up();

level1.get(); // { first: { second: 'yeah' } }
```

### Left, right and down

```js
var Baobab = require('baobab');
var store = new Baobab({
  list: [[1, 2], [3, 4]],
  longList: ['one', 'two', 'three', 'four', 'five']
});

var list = tree.select('list');
var three = tree.select('longList', 2);

// Down to first item, and right to next item
list.down().right().get(); // [3,4]

// Select array at index 1, down to first item, then next item
list.select(1).down().right().get(); // 4

two.leftmost().get(); // 'one'

twoCursor.rightmost().get(); // 'five'
```