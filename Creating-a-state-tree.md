```js
var Baobab = require('baobab');

// You can use any data structure that reflects how
// your application is built
var tree = new Baobab({
  home: {
    feed: {
      isLoading: false,
      items: []
    }
  }
});

module.exports = tree;

```

## Big trees
You can split domains of your tree into different modules.
```js
var Baobab = require('baobab');
var homeState = require('./states/home.js');
var adminState = require('./states/admin.js');
var profileState = require('./states/profile.js');

var tree = new Baobab({
  home: homeState,
  admin: adminState,
  profile: profileState
});

module.exports = tree;
```

*states/home.js*
```js
module.exports = {
  feed: {
    isLoading: false,
    items: []
  }
};
```