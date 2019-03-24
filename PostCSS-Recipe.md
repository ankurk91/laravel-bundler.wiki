[PostCSS](https://github.com/postcss/postcss) loader is already configured with `autoprefixer` and `cssnano`.

In order to override default configuration; you can create your own PostCSS config file on project root. 
File name can be one of `.postcssrc`, `.postcssrc.json`, `.postcssrc.js`, `postcss.config.js`

Laravel Bunlder will skip its default config and should pick right configuration automatically.

The default config looks like this - `postcss.config.js`
```js
module.exports = {
  plugins: [
    require('autoprefixer')({
      // browsers: ['> 1%', 'not IE 11']
    }),
    require('cssnano')({
      preset: [
        'default', {
          discardComments: {
            removeAll: true,
          },
        }]
    })
  ]
}
```