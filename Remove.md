```js
var Baobab = require('baobab');

var tree = new Baobab({
  items: ['foo'],
  user: {
    name: 'Bob'
  }
});

tree.select('items', 0).remove();

tree.select('user', 'name').remove();

// On update event
tree.get();
>>> { items: [], user: {} }
```