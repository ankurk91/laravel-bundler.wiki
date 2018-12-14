### Install required dependencies
```
yarn add vue
```
::warning: `vue` and `vue-template-compiler` version should be same. 
If you get an error regarding versions, you can install `vue-template-compiler` in your project to match the versions.
```
yarn add --dev vue-template-compiler
```
### Update your `webpack.config.js`
You no need to adjust anything here. 
All required loaders and plugin comes pre-configured.

### Notes
* Your styles from `*.vue` SFC will be extracted and merged with the main `app.css`.
* You can use css or sass within vue SFC, if you want other pre-processor support; you need to configure them manually.
