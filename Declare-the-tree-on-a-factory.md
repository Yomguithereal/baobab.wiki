Declare your Baobab tree on a factory:

```js
angular.module('myApp')
  .factory('AppState', function($rootScope) {
  
  var initialState = {
    foos: [1, 2, 3],
    bars: ['a', 'b']
  };

  var config = {
    maxHistory: 10
  };

  var tree = new Baobab(
    initialState,
    config
  );

  // Important: 
  // Trigger angular dirty checking
  // so that the views are rendered
  // every time the tree updates
  state.on('update', function () {
    setTimeout(function () {
      $rootScope.$apply();
    }, 0);
  });

  return state;
});
```
