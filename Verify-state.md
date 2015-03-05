```js
var Baobab = require('baobab');

var store = new Baobab({
  todos: ['foo'],
  user: {
    foo: 'bar'
  }
});

store.select('todos').isBranch(); // true
store.select('user').isBranch(); // true 
store.select('todos', 1).isLeaf(); // true
store.select('user', 'foo').isLeaf(); // true
```
