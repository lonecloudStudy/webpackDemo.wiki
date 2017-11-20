1.在package.json中加入
```
"scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "dev": "webpack --colors --progress --watch"
  },
```
2.新建webpack.config.js
```
var path = require('path');

module.exports = {
    entry: "./src/script/main.js",
    output: {
        path: path.resolve(__dirname, './dist'),
        filename: "bundle.js"
    }
};
```
3.然后在bash中加入输入npm run dev
即可打包