```js
var Baobab = require('baobab');
var fetch = require('fetch');

var store = new Baobab({
  todos: [],
  isLoading: false
});

// Grabbing existing todos from server
store.set('isLoading', true);
fetch('/todos', function (todos) {
  store.select('todos').edit(todos);
  store.set('isLoading', false);
});

// Adding a new todo
store.select('todos').unshift({title: 'foo'});

```