```js
var Baobab = require('baobab');

var store = new Baobab({
  todos: {
    isLoading: false,
    items: [{id: '123', title: 'foo'}]
  }
});

// Select with string
store.select('todos');

// Select with index
store.select('todos', 'items', 0);

// Select with object
store.select('todos', 'items', {id: '123'});

// Select by multiple select
store.select('todos').select('items');
store.select('todos').select('items').select(0);

// Select by multiple arguments
store.select('todos');
store.select('todos', 'isLoading');
store.select('todos', 'items', 0);
store.select('todos', 'items', {id: '123'});

// Select by array
store.select(['todos']);
store.select(['todos', 'isLoading']);
store.select(['todos', 'items', 0]);
store.select(['todos', 'items', {id: '123'}]);

// Combine
store.select(['todos'], 'items').select(0);
store.select(['todos'], 'items').select({id: '123');

// Filter arrays
store.select('todos', 'items', function (todo) {
  return todo.completed;
});

// You can also point to data that is not set yet,
// but might be later
store.select('i_will_have_some_data_later');

```