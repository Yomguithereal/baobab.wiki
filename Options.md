- [autoCommit](#autoCommit)
- [asynchronous](#asynchronous)
- [mixins](#mixins)
- [shiftReferences](#shiftReferences)
- [clone](#clone)
- [cloningFunction](#cloningFunction)
- [cursorSingletons](#cursorSingletons)
- [maxHistory](#maxHistory)
- [typology](#typology)
- [validate](#validate)

By default Baobab triggers events like this:

```js
var Baobab = require('baobab');
var store = new Baobab({
  todos: []
}, {
  asynchronous: false
});

store.on('update', function () {

  // Runs last, only once, mutations are batched
  console.log('update'); 
});

store.select('todos').push('foo');
console.log('first mutation'); // Runs 1.
store.select('todos').push('bar');
console.log('second mutation'); // Runs 2.
```


# autoCommit
When you use the mutation methods of Baobab (push, set, merge etc.) it will batch up these changes and make one single commit, which then triggers update events. By turning off autoCommit you can control exactly when Baobab should to this operation. This is useful if you have a large application and need to fine control when updates are to be emitted.

```js
var Baobab = require('baobab');
var store = new Baobab({
  todos: []
}, {
  autoCommit: false // Default: true
});

store.on('update', function () {

  // Runs first, but only once
  console.log('update');
});

store.select('todos').push('foo'); // Will not trigger event
store.select('todos').push('bar'); // Will not trigger event
store.commit(); // Triggers the event synchronously
console.log('Committed'); // Runs last
```

# asynchronous
In combination with the default `autoCommit: true` you can control if you want events to trigger synchronously on every single mutation. This has a performance hit, but makes the code more predictable.

```js
var Baobab = require('baobab');
var store = new Baobab({
  todos: []
}, {
  asynchronous: false // Default: true
});

store.on('update', function () {
  console.log('update'); // Runs 1. and 3.
});

store.select('todos').push('foo');
console.log('first mutation'); // Runs 2.
store.select('todos').push('bar');
console.log('second mutation'); // Runs 4.
```

# mixins
Optional React JS mixins to merge with baobab's ones. Especially useful is adding the **PureRenderMixin** from React JS. The Baobab mixin will run first, so that you can access the cursors created.

```js
var Baobab = require('baobab');
var React = require('react/addons');

var store = new Baobab({
  todos: []
}, {
  mixins: [React.PureRenderMixin]
});
```

# shiftReferences
Tell the tree to shift references of the objects it updates so that functions performing shallow comparisons (such as the one used by the React JS PureRenderMixin), can assess that data changed.

```js
var Baobab = require('baobab');
var React = require('react/addons');

var store = new Baobab({
  todos: []
}, {
  shiftReferences: true, // Default: false
  mixins: [React.PureRenderMixin]
});
```

# clone
When you use the `get()` method on cursors, the data retrieved will be cloned. This has a performance hit, but makes sure that you are unable to mutate the data inside the tree. This is more a discipline issue really. You should not mutate state directly, but if you feel paranoid.

```js
var Baobab = require('baobab');
var store = new Baobab({
  todos: []
}, {
  clone: true // Default: false
});

var data = store.get();
data.todos.push('foo');

// Still empty, as opposed to default behavior
store.get(); // { todos: [] }
```

# cloningFunction
The library's cloning method is minimalist on purpose and won't cover edgy cases. You remain free to pass your own more complex cloning function to the tree if needed.

```js
var Baobab = require('baobab');
var mySafeDeepClone = require('./mySafeDeepClone');

var store = new Baobab({
  todos: []
}, {
  cloningFunction: mySafeDeepClone
});
```

# cursorSingletons
By default, a baobab tree stashes the created cursor so only one would be created per path. You can override this behavior by setting cursorSingletons to false.

```js
var Baobab = require('baobab');

var store = new Baobab({
  todos: []
}, {
  cursorSingletons: false // Default: true
});

var cursorA = store.select('todos');
var cursorB = stor.select('todos');

cursorA === cursorB // false, as opposed to true with default setting

```

# maxHistory
Max number of records the tree is allowed to store within its internal history.

```js
var Baobab = require('baobab');

var store = new Baobab({
  todos: []
}, {
  maxHistory: 1 // Default: 0
});

store.on('update', function () {
  store.get(); // { todos: ['foo'] }
  store.undo();
  store.get(); // { todos: [] }
});

store.select('todos').push('foo');

```
# typology
A custom typology to be used to validate the tree's data.

# validate
A typology schema ensuring the tree's data is valid.