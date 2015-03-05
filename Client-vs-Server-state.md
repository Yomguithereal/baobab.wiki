One of the more difficult mindsets is how you combine state that is collected from the server with state that is related to your UI. An example of this would be todos. Lets say you fetch todos from the server. While this is happening you want to indicate in the UI that a fetching of todos is pending. Also, when you add a new todo you want to do an optimistic update that tells the UI that is in pending state. If the save is successful you want to indicate that, and if it is an error you also want that indicated. So how would you handle this with a **Baobab** tree?

As we know we need a tree and an event hub.

*tree.js*
```js
var Baobab = require('baobab');

var tree = new Baobab({
  todos: [],
  isPending: false,
  error: null
});

module.exports = tree;
```

*events.js*
```js
var Emmet = require('emmet');
module.exports = new Emmet();
```

Let us start with our fetching of todos:

*fetchTodos.js*
```js
var tree = require('./tree.js');
var ajax = require('ajax'); // Some promise based ajax API
module.exports = function() {
  tree.set('isPending', true);
  tree.set('error', null);
  return ajax.get('/todos')
    .success(function (todos) {
      tree.set('todos', todos);
      tree.set('isPending', false);
    })
    .error(function (err) {
      tree.set('error', err);
      tree.set('isPending', false);
    });
};
```

We most certainly want to start loading these todos immediately, but if an error occurs we want to be able to retry, so we have to hook this up to an event.

*main.js*
```js
var events = require('./events');
var fetchTodos = require('./fetchTodos.js');

events.on('fetchTodos', fetchTodos);

events.emit('fetchTodos');
```

The todos being fetched now has the structure: `{ title: 'foo', completed: false }`. So let us take a look at how we would add a new todo with optimistic updates.