```js
var Baobab = require('baobab');

var tree = new Baobab({
  todos: {
    items: [],
    isLoading: false,
  }
});

tree.select('todos', 'items').unshift({title: 'bar'});
```