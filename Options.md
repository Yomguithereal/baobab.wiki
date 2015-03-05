#### autoCommit boolean [true] 
When you use the mutation methods of Baobab (push, set, merge etc.) it will batch up these changes and make one single commit, which then triggers update events. By turning off autoCommit you can control exactly when Baobab should to this operation. This is useful if you have a large application and need to fine control when updates are to be emitted.

```js
var Baobab = require('baobab');
var store = new Baobab({
  todos: []
}, {
  autoCommit: false
});

store.on('update', function () {
  // Will trigger synchronously with the
  // commit
});

store.select('todos').push('foo'); // Will not trigger event
store.select('todos').push('bar'); // Will not trigger event
store.commit(); // Triggers the event synchronously
```

#### asynchronous boolean [true]
Should the tree delay the update to the next frame or fire them synchronously?
clone boolean [false]: by default, the tree will give access to references. Set to true to clone data when retrieving it from the tree if you feel paranoid and know you might mutate the references by accident or need a cloned object to handle.
cloningFunction function: the library's cloning method is minimalist on purpose and won't cover edgy cases. You remain free to pass your own more complex cloning function to the tree if needed.
cursorSingletons boolean [true]: by default, a baobab tree stashes the created cursor so only one would be created by path. You can override this behaviour by setting cursorSingletons to false.
maxHistory number [0]: max number of records the tree is allowed to store within its internal history.
mixins array: optional mixins to merge with baobab's ones. Recommending the pure render one from react.
shiftReferences boolean [false]: tell the tree to shift references of the objects it updates so that functions performing shallow comparisons (such as the one used by the PureRenderMixin, for instance), can assess that data changed.
typology Typology|object: a custom typology to be used to validate the tree's data.
validate object: a typology schema ensuring the tree's data is valid.