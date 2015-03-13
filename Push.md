```js
var Baobab = require('baobab');

var tree = new Baobab({
  items: ['foo']
});

tree.select('items').push('bar');

tree.select('items').get(); // ['foo', 'bar']
```