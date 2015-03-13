```js
var Baobab = require('baobab');

var tree = new Baobab({
  user: {
    name: 'Bob'
  }
});

tree.select('todos').set('isLoading', true);
```