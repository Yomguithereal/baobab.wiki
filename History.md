```js
var Baobab = require('baobab');
var store = new Baobab({
  name: 'Maria'
}, {
  maxHistory: 1
});

baobab.set('name', 'Isabella');

// On next frame, when update has been committed
baobab.get('name')
>>> 'Isabella'
baobab.undo();
baobab.get('name')
>>> 'Maria'
```

*Related Methods*

```js
// Check whether our tree hold records
baobab.hasHistory();
>>> true

// Retrieving history records
baobab.getHistory();
```