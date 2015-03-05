For optimized rendering "out of the box" set two options to your storage.

```js
var Baobab = require('baobab');
var React = require('react/addons');

var store = new Baobab({
  todos: []
}, {
  shiftReferences: true,
  mixins: [React.addons.PureRenderMixin]
});

```

Do not confuse `react/addons` with `react-addons`. The latter does not include the **PureRenderMixin**.