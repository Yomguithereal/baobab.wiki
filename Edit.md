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

tree.select('todos', 'items').edit([{title: 'foo'}]); 

tree.select('todos', 'isLoading').edit(true);

tree.select('user').edit({name: 'Lars', age: 31});
```