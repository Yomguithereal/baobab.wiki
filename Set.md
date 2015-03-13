```js
var Baobab = require('baobab');

var tree = new Baobab({
  user: {
    name: 'Bob'
  }
});

tree.select('user').set('name', 'Danny');

// On update
tree.select('user').get();
>>> { name: 'Danny' }
```