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
You can split domains of your store into different modules.
```js
var Baobab = require('baobab');
var homeState = require('./states/home.js');
var adminState = require('./states/admin.js');
var profileState = require('./states/profile.js');

var store = new Baobab({
  home: homeState,
  admin: adminState,
  profile: profileState
});

module.exports = store;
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
