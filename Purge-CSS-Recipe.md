### Install dependencies
```
yarn add --dev purgecss-webpack-plugin glob-all
```
### Update your `webpack.config.js`
```js
const Helpers = require('laravel-bundler/helpers');

module.exports = require('laravel-bundler')({
  entry: {
    app: './resources/js/app.js',
  },
},
Helpers.isProduction() ? require('laravel-bundler/recipe/purgeCss') : {}
);
```
You are done. Now Purge CSS is only enabled in production mode.

### Custom options
Purge css options can imported from `laravel-bundler/recipe/purgeCss/options.js`