## Creating a storage
```js
var Baobab = require('baobab');

var store = new Baobab({
  todos: []
});

```

## Pointing into the storage (cursor) and getting state
```js
var Baobab = require('baobab');

var store = new Baobab({
  todos: []
});

// We create a cursor
var todos = store.select('todos');

// We can create a cursor to non existing data too
var notifications = store.select('notifications');

// Grabbing data
todos.get(); // []
notifications.get(); // undefined

```