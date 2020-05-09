### Install dependencies
```
yarn add --dev webpack-notifier
```
### Update your `webpack.config.js`
```js
module.exports = require('laravel-bundler')({
  entry: {
    app: './resources/js/app.js',
  },
},
require('laravel-bundler/src/recipes/notifications')
);
```
You are done.