Babel loader with `@babel/preset-env` is already configured for you.

In order to override default configuration; you can create your own config file on project root.
File name can one of `.babelrc`, `.babelrc.js`, `babel.config.js`

Laravel Bundler will skip its default config and should pick right configuration automatically.


The default config looks like this - `babel.config.js`
```js
module.exports = {
  presets: [
    [
      '@babel/preset-env',
      {
        debug: false,
        modules: false,
        forceAllTransforms: true,
        useBuiltIns: false,
        targets: {
          // https://browserl.ist/?q=%3E+1%25%2C+not+IE+11
          // browsers: ['> 1%', 'not IE 11']
        }
      }
    ]
  ],
  plugins: [],
}
```


### Dynamic Imports
[Dynamic imports](https://webpack.js.org/guides/code-splitting/#dynamic-imports) (Async Components in Vue) is not enabled by default. Follow these steps in order to enable this feature.
```
yarn add @babel/plugin-syntax-dynamic-import --dev
```
Create a `babel.config.js` in your project and paste the content from above example.
Add the plugin to babel config -
```js
  plugins: ["@babel/plugin-syntax-dynamic-import"],
```
Then in your code, you can import components like this
```js
// app.js
// Good old Regular component
import UserProfile from './Components/UserProfile.vue';

// Dynamic component
const  UsersList = () => import(/* webpackChunkName: "chunks/user-list" */ './Components/UsersList.vue');
```
That's it. 
Your component will extracted to `public/js/chunks/` as a separate file and will be loaded only when required.
