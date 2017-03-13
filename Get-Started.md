### Install

```bash
npm install caffeine-script
```
### Use

##### Command

Once you install, you can compile and execute .caf files. The command-line arguments for `caf` are patterned after CoffeeScript's `coffee`, so they should feel familiar. There is no REPL (interactive mode) yet - coming soon.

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

### Syntax Highlighting

* **github** The closest option is CoffeeScript. It's OK, but it misses a lot. Github does not allow 3rd party syntax highlighting. We need your help! Please contribute to the [conversation](https://github.com/github/linguist/issues/2598#issuecomment-276030036).