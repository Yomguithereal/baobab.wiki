```js
var Baobab = require('baobab');

var store = new Baobab({
  todos: [],
  isLoading: false
});

// Get all state
store.get(); // { todos: [], isLoading: false }

// Get from cursor
store.select('todos').get(); // []

// Get from unset cursor
store.select('i_do_not_exist').get(); // undefined

```