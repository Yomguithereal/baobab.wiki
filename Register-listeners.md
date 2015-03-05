```js
var Baobab = require('baobab');

var store = new Baobab({
  todos: []
});

// Register to updates
store.select('todos').on('update', function () {
  // I triggered 
});

store.select('todos').push('foo');

// Register to state being removed from storage
store.select('todos').on('irrelevant', function () {
  // I triggered
});

store.edit({});

// Register to state being added to storage
store.select('todos', 0).on('relevant', function () {
  // I triggered
});

store.select('todos').push('foo');
```

### Combined listeners
At times, you might want to listen to updates concerning a logical combination of cursors. For instance, you might want to know when two cursors both updated or when either one or the other did.

```js
var Baobab = require('baobab');

var store = new Baobab({
  todos: [],
  emails: [],
  notifications: []
});

var todos = store.select('todos');
var notifications = store.select('notifications');
var emails = store.select('emails');

// Simple "or" combination
var todosOrNotifications = todos.or(notifications);

// Simple "and" combination
var todosAndNotifications = todos.and(notifications);

// Complex combination
var todosOrEmailsAndNotifications = todos.or(emails).and(notifications);

// Listening to events
todosOrEmailsAndNotifications.on('update', handler);

// Releasing a combination to avoid leaks
todosOrEmailsAndNotifications.release();
```