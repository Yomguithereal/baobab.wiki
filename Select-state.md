```js
var Baobab = require('baobab');

var store = new Baobab({
  todos: {
    isLoading: false,
    items: []
  }
});

// Select by multiple select
todos.selector('todos').select('items');
todos.selector('todos').select('items').select(0);

// Select by multiple arguments
todos.select('todos');
todos.select('todos', 'isLoading');
todos.select('todos', 'items', 0);

// Select by array
todos.select(['todos']);
todos.select(['todos', 'isLoading']);
todos.select(['todos', 'items', 0]);

// Combine
todos.select(['todos'], 'items').select(0);

// You can also point to data that is not set yet,
// but might be later
todos.select('i_will_have_some_data_later');

```