```js
var Baobab = require('baobab');

var tree = new Baobab({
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
tree.select('todos', 'items').edit([{title: 'foo'}]); 

tree.select('todos', 'isLoading').edit(true);

tree.select('user').edit({name: 'Lars', age: 31});

/*
 * APPLY (universal)
 */
tree.select('todos', 'items').apply(function (items) {
  return items.concat({title: 'foo'});
});

tree.select('todos', 'isLoading').apply(function (isLoading) {
  return !isLoading;
});

tree.select('user').apply(function (user) {
  user.age = 32;
  return user;
});

/*
 * SET (objects)
 */
tree.select('todos').set('isLoading', true);

/*
 * MERGE (objects)
 */
tree.select('user').merge({ age: 30, likes: 'apples'});

/*
 * PUSH (arrays)
 */
tree.select('todos', 'items').push({title: 'foo'});

/*
 * UNSHIFT (arrays)
 */
tree.select('todos', 'items').unshift({title: 'bar'});

```