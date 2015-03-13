```js
var Baobab = require('baobab');

var tree = new Baobab({
  items: ['foo']
});

tree.select('items').unshift('bar');

tree.select('items').get(); // ['bar', 'foo']
```