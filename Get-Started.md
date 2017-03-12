### Install

```bash
npm install caffeine-script
```
### Use

##### Command
```bash
> caf --help
```


##### Node
```javascript
require('caffeine-mc/register');
```

##### Webpack - webpack.config.js
```javascript
module.exports = {
  module: {
    rules: [{
      test: /\.caf$/,
      use: ['caffeine-mc/webpack-loader']
    }]
  }
}
```
