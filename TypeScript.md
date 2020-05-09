* Install required dependencies
```
yarn add ts-loader typescript --dev
```
* Create initial ts [config](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html) file in your project root
```
node_modules/.bin/tsc --init
```
* Update `webpack.config.js` file like:
```js
module.exports = require('laravel-bundler')({
    entry: {
      app: './resources/js/index.ts',
    }
  },
  require('laravel-bundler/src/recipes/typescript.js')
);
```