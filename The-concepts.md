## The three basic parts

### The storage
*store.js*
```js
var Baobab = require('baobab');
var React = require('react/addons');

var store = new Baobab({
  todos: []
}, {
  shiftReferences: true,
  mixins: [React.addons.PureRenderMixin]
});

module.exports = store;
```

### The event hub
It is suggested that you use emmet as event hub, as that is what Baobab uses. Less dependencies for your app.

*events.js*
```js
var Emmet = require('emmet');
module.exports = new Emmet();
```

### Components
*App.jsx*
```js
var store = require('./store.js');
var events = require('./events.js');
var React = require('react');

var Todos = React.createClass({
  mixins: [store.mixin],
  cursors: {
    todos: ['todos']
  },
  getInitialState: function () {
    return {title: ''};
  },
  updateTitle: function (event) {
    this.setState({title: event.target.value});
  },
  addTodo: function () {
    events.emit('addTodo', this.state.title);
    this.setState({title: ''});
  },
  renderTodo: function (todo) {
    return (
      <li>{todo.title}</li>
    );
  },
  render: function () {
    return (
      <div>
        <form ng-submit={this.addTodo}>
          <input type="text" value={this.state.title} onChange={this.updateTitle}/>
        </form>
        <ul>
         {this.state.cursors.todos.map(this.renderTodo)}
        </ul>
      </div>
    );
  }
});
```

## Summary
Ideally the only thing your components depend on is the store and the event hub. That makes your components completely decoupled from your business logic. This is important to keep your application manageable and scaleable. It also makes it very easy to introduce isomorphism. 