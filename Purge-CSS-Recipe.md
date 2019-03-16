⚠️ This recipe will be removed from v0.10.0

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

### Customise options
You can customise options like this
```js
const Helpers = require('laravel-bundler/helpers');
const PurgeCSSPlugin = require('purgecss-webpack-plugin');
const PurgeCSSOptions = require('laravel-bundler/recipe/purgeCss/options');

// Modify the options as per your needs
PurgeCssOptions.whitelistPatterns.push('you-css-class')

module.exports = require('laravel-bundler')({
    entry: {
      app: './resources/js/app.js',
    },
    plugins: Helpers.isProduction() ? [
      new PurgeCSSPlugin(PurgeCSSOptions)
    ] : []
  },
);
```

