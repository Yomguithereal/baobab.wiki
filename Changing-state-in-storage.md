You have several ways of changing the state in your storage. Most of them are traditional API methods like **push**, **concat**, **unshift** etc. for arrays, but you also have **set** and **edit**, as shown below.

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