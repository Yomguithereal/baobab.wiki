```js
var Baobab = require('baobab');

// You can use any data structure that reflects how
// your application is built
var store = new Baobab({
  home: {
    feed: {
      isLoading: false,
      items: []
    }
  }
});

module.exports = store;

```

## Big stores
