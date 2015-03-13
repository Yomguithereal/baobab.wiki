```js
var Baobab = require('baobab');

var tree = new Baobab({
  items: ['foo']
});

tree.select('items').unshift('bar');

// On update event
tree.select('items').get();
>>> ['bar', 'foo']
```