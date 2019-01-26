**You can always pass your custom webpack configs.**

* You can pass any valid configuration, see available webpack [configs](https://webpack.js.org/configuration/).
* Larevel Bundler is using [webpack-merge](https://github.com/survivejs/webpack-merge) smart strategy to merge various configurations.

```js
// webpack.config.js
const webpack = require('webpack');

module.exports = require('laravel-bundler')({
    entry: {
      app: './resources/js/app.js',
    },
    output: {},
    plugins: [],
    module: {
      rules: []
    },
  },
);
```