- [autoCommit](#autoCommit)
- [asynchronous](#asynchronous)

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

#### mixins array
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

#### shiftReferences boolean [false]
Tell the tree to shift references of the objects it updates so that functions performing shallow comparisons (such as the one used by the React JS PureRenderMixin), can assess that data changed.

```js
var Baobab = require('baobab');
var React = require('react/addons');

var store = new Baobab({
  todos: []
}, {
  shiftReferences: true,
  mixins: [React.PureRenderMixin]
});
```

#### clone boolean [false]
When you use the `get()` method on cursors, the data retrieved will be cloned. This has a performance hit, but makes sure that you are unable to mutate the data inside the tree. This is more a discipline issue really. You should not mutate state directly, but if you feel paranoid.

```js
var Baobab = require('baobab');
var store = new Baobab({
  todos: []
}, {
  clone: true
});

var data = store.get();
data.todos.push('foo');

// Still empty, as opposed to default behavior
store.get(); // { todos: [] }
```

#### cloningFunction function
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

#### cursorSingletons boolean [true]
By default, a baobab tree stashes the created cursor so only one would be created per path. You can override this behavior by setting cursorSingletons to false.

```js
var Baobab = require('baobab');

var store = new Baobab({
  todos: []
}, {
  cursorSingletons: false
});

var cursorA = store.select('todos');
var cursorB = stor.select('todos');

cursorA === cursorB // false, as opposed to true with default setting

```

#### maxHistory number [0]
Max number of records the tree is allowed to store within its internal history.
#### typology Typology|object
A custom typology to be used to validate the tree's data.

#### validate object
A typology schema ensuring the tree's data is valid.