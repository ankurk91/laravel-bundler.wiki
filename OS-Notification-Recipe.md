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
require('laravel-bundler/recipe/notifications')
);
```
You are done.