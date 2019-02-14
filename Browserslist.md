[Browserslist](https://github.com/browserslist/browserslist) allows us to share browsers target with various build tools, for example babel, PostCSS, AutoPrefixer etc.

The most simplest way is to create a `.browserslistrc` file on your project root and define browsers list there.
```
> 2%
not IE 11
```

Laravel bundler should auto pick the right configuration.