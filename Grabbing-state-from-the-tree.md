```js
var Baobab = require('baobab');

var tree = new Baobab({
  todos: []
});

// We create a cursor
var todos = tree.select('todos');

// We can create a cursor to non existing data too
var notifications = tree.select('notifications');

// Grabbing data
todos.get(); // []
notifications.get(); // undefined

```