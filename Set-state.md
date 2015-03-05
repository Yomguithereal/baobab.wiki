```js
var Baobab = require('baobab');

var store = new Baobab({
  todos: {
    items: [],
    isLoading: false,
  },
  user: {
    name: 'Bob'
  }
});

// Universal
store.select('todos', 'items').edit([{title: 'foo'}]); 

store.select('todos', 'isLoading').edit(true);

store.select('user').edit({name: 'Lars', age: 31});

store.select('todos', 'items').apply(function (items) {
  return items.concat({title: 'foo'});
});

store.select('todos', 'isLoading').apply(function (isLoading) {
  return !isLoading;
});

store.select('user').apply(function (user) {
  user.age = 32;
  return user;
});

// Objects
store.select('todos').set('isLoading', true);

store.select('user').merge({ age: 30, likes: 'apples'});

// Arrays
store.select('todos', 'items').push({title: 'foo'});

store.select('todos', 'items').unshift({title: 'bar'});

```