### Why does the caret on my input jump when syncing with Baobab storage?

First of all you might consider not doing this. It is very unlikely that something else in your application needs to know about every single keypress to an input. It is recommended to move the value of the input into the store, when it actually is required.

If you do want to update on each keypress though, you have to commit the change, unless you have set `asynchronous: false` in your options.

```jsx
var store = new Boabab({
  inputValue: null
});

var Input = React.createClass({
  mixins: [store.mixin],
  cursors: {
    value: ['inputValue']
  },
  onChange: function(event) {
    this.cursors.value.edit(event.target.value);
    store.commit();
  },
  render: function() {
    return <input onChange={this.onChange} value={this.state.cursors.value} />;
  }
});
```

### My storage data seems to be out of sync?

TL;DR: Don't mutate things in your *baobab* storage. Let it handle its own mutations.

For performance and size reasons *baobab* does not (yet?) use an immutable data structure. However, because it aims at producing a one-way data flow for your application state (like **React** would at component level), it must be used like an immutable data structure.

For this reason, don't be surprised if you mutate things and break your app.

```js
// This is bad:
var users = tree.get('users');
users[0].name = 'Jonathan';

// This is also bad:
var o = {hello: 'world'};
tree.set('key', o);
o.hello = 'other world';
```