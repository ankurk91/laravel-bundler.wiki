Babel loader with `@babel/preset-env` is already configured for you.

In order to override default configuration; you can create your own config file on project root.
File name can be one of `.babelrc`, `.babelrc.js`, `babel.config.js`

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

