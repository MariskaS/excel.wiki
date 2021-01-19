[Demo project - Basic Webpack setup](https://github.com/MariskaS/pureJsTemplate/tree/main)

# Content:
1. [Basic Webpack setup](#user-content-basic-webpack-setup)
1. [Add hash](#user-content-add-hash)
1. [Clear dist folder after each build](#user-content-clear-dist-folder-after-each-build)
1. [Add an HTML to the build](#user-content-add-an-html-to-the-build)
1. [Add favicon to the build](#user-content-add-favicon-to-the-build)
1. [Add Sass and minify CSS](#user-content-add-sass-and-minify-css)
1. [Add Babel](#user-content-add-babel)

# Basic Webpack setup
1. Create a repository on GitHub;
2. heck that NodeJs is installed using the command npm -v, if not — [download and install the latest version](https://nodejs.org/en/);
3. Open your project and run the command npm init - If initialization is successful, a package.json is generated in your project;
4. Create an empty file `webpack.config.js` and then follow the instructions. Currently, the command to create an empty file is npm install webpack `webpack-cli --save-dev`;
5. Create a structure:
```
/src
  index.js
```
6. Update webpack.config.js
```js
// webpack.config.js
const path = require('path');

module.exports = {
  // 1. [context]: src is the folder with all the
  // sources and so that webpack would watch all
  // the files in this folder, we write the 'context' field.

  // 2. [__dirname]: responsible for the absolute
  // path to the current folder.
  // In my case, this is the pureJsTemplate folder.
  context: path.resolve(__dirname, 'src'),
  mode: 'development',

  // 3. [entry]: entry point for the application.
  entry: './index.js',

  // 4. [output]: The path and file name where we
  // will add all our javascript code.
  output: {
    filename: 'bundle.js',
    path: path.resolve(__dirname, 'dist')
  }
}
```
7. Update package.json
```js
// package.json
"scripts": {
  ...
  "start": "webpack",
  "build": "webpack --mode production"
},
```
Run the command `npm run start` - If all is well, your dist folder should be generated.   
**Notice:**
* `npm run start` — build non-minified bundle.js
* `npm run build` — build minified bundle.js

# Add hash 
Add hash to the `bundle.js` to avoid caching problems. For example, if you have a constant name `bundle.js` the user who visits your site may not see the latest changes on your site, because the browser caches them, and if the file name always has a different hash, the browser will see the changes and will always download the newer version.
So, update the `webpack.config.js`  
```js
// webpack.config.js
const path = require('path');

module.exports = {
  context: path.resolve(__dirname, 'src'),
  mode: 'development',
  entry: './index.js',
  output: {
    filename: 'bundle.[hash].js',
    path: path.resolve(__dirname, 'dist')
  }
}
```
# Clear dist folder after each build
Now we have a problem that our dist folder is not cleared, let’s fix it.
Install [Clean plugin for webpack](https://www.npmjs.com/package/clean-webpack-plugin) `npm i -D clean-webpack-plugin`
```js
// webpack.config.js
const path = require('path');
const { CleanWebpackPlugin } = require('clean-webpack-plugin');

module.exports = {
  context: path.resolve(__dirname, 'src'),
  mode: 'development',
  entry: './index.js',
  output: {
    filename: 'bundle.[hash].js',
    path: path.resolve(__dirname, 'dist')
  },
  plugins: [
    new CleanWebpackPlugin()
  ]
}
```
# Add an HTML to the build 
Add [HtmlWebpackPlugin](https://webpack.js.org/plugins/html-webpack-plugin/) `npm install --save-dev html-webpack-plugin`  
```js
// webpack.config.js
const path = require('path');
const { CleanWebpackPlugin } = require('clean-webpack-plugin');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  context: path.resolve(__dirname, 'src'),
  mode: 'development',
  entry: './index.js',
  output: {
    filename: 'bundle.[hash].js',
    path: path.resolve(__dirname, 'dist')
  },
  plugins: [
    new CleanWebpackPlugin(),
    new HtmlWebpackPlugin({
      template: 'index.html'
    })
  ]
}
```  
Add file `src/index.html` 
```html
// index.html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport"
        content="width=device-width, user-scalable=no, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>Pure Js Template</title>
</head>
<body>

<div id="app"></div>

</body>
</html>
```
# Add favicon to the build
Install [CopyWebpackPlugin](https://webpack.js.org/plugins/copy-webpack-plugin/) `npm install copy-webpack-plugin --save-dev`   
```js
// webpack.config.js
const path = require('path');
const { CleanWebpackPlugin } = require('clean-webpack-plugin');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const CopyPlugin = require("copy-webpack-plugin");

module.exports = {
  context: path.resolve(__dirname, 'src'),
  mode: 'development',
  entry: './index.js',
  output: {
    filename: 'bundle.[hash].js',
    path: path.resolve(__dirname, 'dist')
  },
  plugins: [
    new CleanWebpackPlugin(),
    new HtmlWebpackPlugin({
      template: 'index.html'
    }),
    new CopyPlugin({
      patterns: [
        {
          from: path.resolve(__dirname, 'src/favicon.ico'),
          to: path.resolve(__dirname, 'dist'),
        }
      ],
    }),
  ]
}
```
Add `favicon.ico` to the src and update your `index.html`  
```html
// index.html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport"
        content="width=device-width, user-scalable=no, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <link rel="shortcut icon" href="favicon.ico">
  <title>Pure Js Template</title>
</head>
<body>

<div id="app"></div>

</body>
</html>
```
# Add Sass and minify CSS 
Install [CssMinimizerWebpackPlugin](https://webpack.js.org/plugins/css-minimizer-webpack-plugin/) and [MiniCssExtractPlugin](https://webpack.js.org/plugins/mini-css-extract-plugin/) `npm install --save-dev mini-css-extract-plugin css-minimizer-webpack-plugin`   
```js
// webpack.config.js
const path = require('path');
const { CleanWebpackPlugin } = require('clean-webpack-plugin');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const CopyPlugin = require("copy-webpack-plugin");
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

module.exports = {
  context: path.resolve(__dirname, 'src'),
  mode: 'development',
  entry: './index.js',
  output: {
    filename: 'bundle.[hash].js',
    path: path.resolve(__dirname, 'dist')
  },
  plugins: [
    new CleanWebpackPlugin(),
    new HtmlWebpackPlugin({
      template: 'index.html'
    }),
    new CopyPlugin({
      patterns: [
        {
          from: path.resolve(__dirname, 'src/favicon.ico'),
          to: path.resolve(__dirname, 'dist'),
        }
      ],
    }),
    new MiniCssExtractPlugin({
      filename: 'bundle.[hash].css',
    }),
  ]
}
```
* Install [sass-loader](https://webpack.js.org/loaders/sass-loader/) `npm install sass-loader sass --save-dev`
* Install [css-loader](https://webpack.js.org/loaders/css-loader/) `npm install --save-dev css-loader`  
```js
// webpack.config.js
const path = require('path');
const { CleanWebpackPlugin } = require('clean-webpack-plugin');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const CopyPlugin = require("copy-webpack-plugin");
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

module.exports = {
  context: path.resolve(__dirname, 'src'),
  mode: 'development',
  entry: './index.js',
  output: {
    filename: 'bundle.[hash].js',
    path: path.resolve(__dirname, 'dist')
  },
  plugins: [
    new CleanWebpackPlugin(),
    new HtmlWebpackPlugin({
      template: 'index.html'
    }),
    new CopyPlugin({
      patterns: [
        {
          from: path.resolve(__dirname, 'src/favicon.ico'),
          to: path.resolve(__dirname, 'dist'),
        }
      ],
    }),
    new MiniCssExtractPlugin({
      filename: 'bundle.[hash].css',
    }),
  ],
  module: {
    rules: [
      {
        test: /\.s[ac]ss$/i,
        use: [
          {
            loader: MiniCssExtractPlugin.loader,
          },
          'css-loader',
          'sass-loader',
        ],
      }
    ],
  },
}
```  
Update `index.js`  
```js
// Index.js
import './scss/index.scss'
```
# Add Babel 
* `npm install --save-dev babel-loader @babel/core`
* `npm install @babel/preset-env --save-dev`
```js
// webpack.config.js
const path = require('path');
const { CleanWebpackPlugin } = require('clean-webpack-plugin');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const CopyPlugin = require("copy-webpack-plugin");
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

module.exports = {
  context: path.resolve(__dirname, 'src'),
  mode: 'development',
  entry: './index.js',
  output: {
    filename: 'bundle.[hash].js',
    path: path.resolve(__dirname, 'dist')
  },
  plugins: [
    new CleanWebpackPlugin(),
    new HtmlWebpackPlugin({
      template: 'index.html'
    }),
    new CopyPlugin({
      patterns: [
        {
          from: path.resolve(__dirname, 'src/favicon.ico'),
          to: path.resolve(__dirname, 'dist'),
        }
      ],
    }),
    new MiniCssExtractPlugin({
      filename: 'bundle.[hash].css',
    }),
  ],
  module: {
    rules: [
      {
        test: /\.s[ac]ss$/i,
        use: [
          {
            loader: MiniCssExtractPlugin.loader,
          },
          'css-loader',
          'sass-loader',
        ],
      },
      {
        test: /\.m?js$/,
        exclude: /node_modules/,
        use: {
          loader: 'babel-loader',
          options: {
            presets: ['@babel/preset-env']
          },
        },
      }
    ],
  },
}
```
