```js
var Baobab = require('baobab');

var store = new Baobab({
  todos: []
});

// Register to updates
store.select('todos').on('update', function () {
  // I triggered 
});

store.select('todos').push('foo');

// Register to state being removed from storage
store.select('todos').on('irrelevant', function () {
  // I triggered
});

store.edit({});

// Register to state being added to storage
store.select('todos', 0).on('relevant', function () {
  // I triggered
});

store.select('todos').push('foo');
```