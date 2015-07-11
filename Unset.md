```js
var Baobab = require('baobab');

var tree = new Baobab({
  colors: ['red', 'blue', 'green'],
  languages: {
    google: ['js', 'python'],
    microsoft: ['js', 'typescript']
  }
});

tree.select('colors').unset();

tree.unset(['languages', 'google']);

// On update event
tree.get();
>>> { languages: { microsoft: [ 'js', 'typescript' ] } }
```