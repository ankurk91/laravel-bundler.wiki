### Install required dependencies 
```
yarn add vue@^2 vue-template-compiler@^2
```
:warning: `vue` and `vue-template-compiler` versions should be same. 
### Update your `webpack.config.js`
You no need to adjust anything here. 
All required loaders and plugin comes pre-configured.

### Notes
* Your styles from `*.vue` SFC will be extracted and merged with the main `app.css`.
* You can use css or sass within vue SFC, if you want other pre-processor support; you need to configure them manually.
* You can also use CSS modules
