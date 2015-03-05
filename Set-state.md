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

/*
 * EDIT (universal)
 */
store.select('todos', 'items').edit([{title: 'foo'}]); 

store.select('todos', 'isLoading').edit(true);

store.select('user').edit({name: 'Lars', age: 31});

/*
 * APPLY (universal)
 */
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

/*
 * SET (objects)
 */
store.select('todos').set('isLoading', true);

/*
 * MERGE (objects)
 */
store.select('user').merge({ age: 30, likes: 'apples'});

/*
 * PUSH (arrays)
 */
store.select('todos', 'items').push({title: 'foo'});

/*
 * UNSHIFT (arrays)
 */
store.select('todos', 'items').unshift({title: 'bar'});

```