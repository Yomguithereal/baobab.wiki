```js
var Baobab = require('baobab');

var tree = new Baobab({
  user: {
    name: 'Bob'
  }
});

tree.select('user').set('name', 'Danny');

// On update event
tree.select('user').get();
>>> { name: 'Danny' }
```