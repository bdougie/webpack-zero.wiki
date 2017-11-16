Now that you have you project setup we need to focus on getting webpack setup and doing what it needs to. 

From here on out, I am going to refer to running the webpack CLI which just means type webpack in your terminal and press enter. 

Run the webpack CLI and hitting enter. This should provide a helpful error message stating that we have no output webpack.config.js file.


    webpack
    
    # Error message in terminal
    No configuration file found and no output filename configured via CLI option.
    A configuration file could be named 'webpack.config.js' in the current directory. 
    Use --help to display the CLI options.  

This is a simple fix and only requires us to create that config file. You will also need to add a module to export from your webpack.config.js file.  


    touch webpack.config.js 
    echo 'module.exports = {}' > webpack.config.js 

Your config should now look like this.


    // webpack.config.js
    module.exports = {}

If you are not familiar with module exporting in JavaScript, a module encapsulates related code into a single unit of code. It is common to share JavaScript files through the use of modules and webpack is giant exported module. Based on the keys set in module ,webpack can generate your bundle. You can learn more about JavaScript modules from sitepoint.

Webpack is built on 4 basic concepts, which I go into much greater detail in a previous post. These concepts include the Entry, Output, Loader, and Plugins and are all the available options for a webpack.config.js. Every thing you can possibly do falls within those concepts.

Entry and Output
Run the webpack CLI and take note of the new error message. This error message is because we did not adding anything to an entry and out destination to your webpack.config.js module. Output is necessary and will let webpack know where to place the result from bundling.


    ...
    Error: 'output.filename' is required, either in config file or as --output-filename

Add an output key and make the destination bundle.js. There is not rule that for naming, but it is common to see the output of webpack called bundle or something similar. This will make more sense later on when have something to actually to bake into our bundle. For now we are just going to be bundling into one JavaScript file, but it is common to create a folder where all static assets are placed. 


    module.exports = {
      output: {
        filename: 'bundle.js'
      }
    }

If you now run the webpack CLI, you will see a new error stating that there is no entry set up.


    Configuration file found but no entry configured. 

The Entry is what webpack actually bundles. You can have multiple entry points to perform more advanced features like code splitting and vendor dependency management. For now just create an index.js with some JavaScript in it. 


    // index.js
    echo console.log('¡Hola Mundo!') > index.js

Now add index.js to the Entry point of your webpack module. Go ahead add the path dependecy as well


    module.exports = {
      entry:'./index.js',
      output: {
        filename: 'bundle.js'
      }
    }

If you now run the webpack CLI, you should get an error and now have successfully bundled. So what happened? The answer nothing yet, but remember with great power comes, great responsibility. 


    Hash: fc1fcae6c941947e2d32
    Version: webpack 3.8.1
    Time: 61ms
        Asset    Size  Chunks             Chunk Names
    bundle.js  2.5 kB       0  [emitted]  main
       [0] ./index.js 28 bytes {0} [built]
         

Webpack has created a bundle.js that looks exactly like you index.js, well sort of. Webpack took all your modules and made that dependency graph and place it in what looks like comments at the top of your bundle. I am not going to break that down now because that is reading for robots. However, if you if you look at the bottom of the file you can see our original console.log made it.


    // bundle.js
    /******/ (function(modules) { // webpackBootstrap
    /******/         // The module cache
    /******/         var installedModules = {};
    /******/
    /******/         // The require function
    /******/         function __webpack_require__(moduleId) {
    /******/
    /******/                 // Check if module is in cache
    /******/                 if(installedModules[moduleId]) {
    /******/                         return installedModules[moduleId].exports;
    /******/                 }
    /******/                 // Create a new module (and put it into the cache)
    /******/                 var module = installedModules[moduleId] = {
    /******/                         i: moduleId,
    /******/                         l: false,
    /******/                         exports: {}
    /******/                 };
    /******/
    /******/                 // Execute the module function
    /******/                 modules[moduleId].call(module.exports, module, module.exports, __webpack_require__);
    /******/
    /******/                 // Flag the module as loaded
    /******/                 module.l = true;
    /******/
    /******/                 // Return the exports of the module
    /******/                 return module.exports;
    /******/         }
    /******/
    /******/
    /******/         // expose the modules object (__webpack_modules__)
    /******/         __webpack_require__.m = modules;
    /******/
    /******/         // expose the module cache
    /******/         __webpack_require__.c = installedModules;
    /******/
    /******/         // define getter function for harmony exports
    /******/         __webpack_require__.d = function(exports, name, getter) {
    /******/                 if(!__webpack_require__.o(exports, name)) {
    /******/                         Object.defineProperty(exports, name, {
    /******/                                 configurable: false,
    /******/                                 enumerable: true,
    /******/                                 get: getter
    /******/                         });
    /******/                 }
    /******/         };
    /******/
    /******/         // getDefaultExport function for compatibility with non-harmony modules
    /******/         __webpack_require__.n = function(module) {
    /******/                 var getter = module && module.__esModule ?
    /******/                         function getDefault() { return module['default']; } :
    /******/                         function getModuleExports() { return module; };
    /******/                 __webpack_require__.d(getter, 'a', getter);
    /******/                 return getter;
    /******/         };
    /******/
    /******/         // Object.prototype.hasOwnProperty.call
    /******/         __webpack_require__.o = function(object, property) { return Object.prototype.hasOwnProperty.call(object, property); };
    /******/
    /******/         // __webpack_public_path__
    /******/         __webpack_require__.p = "";
    /******/
    /******/         // Load entry module and return exports
    /******/         return __webpack_require__(__webpack_require__.s = 0);
    /******/ })
    /************************************************************************/
    /******/ ([
    /* 0 */
    /***/ (function(module, exports) {
    
    console.log('¡Hola Mundo!')
    
    
    /***/ })
    /******/ ]);
    

This is so amazing! You are now a webpack expert, feel free to add me as a reference for your Senior Java Engineer applications, but there is still more we can do with webpack. Having an entrypoint and output for webpack to bundle your is only the beginning. I want to show you how we can add onto this with loaders.

Loaders
Loaders are the concept of webpack that does tedious for you. We are going to add React to our project and in order use the latest React with JSX, we will need to add a babel-loader. Babel is a code transpilier that allows you to write code in the flavor you need and have it transpile to a version readable by non-supported browsers. 

Replace the below code in your index.js and run the webpack CLI. 


    class World {
      hello() { console.log('¡Hola Mundo!'); }
    }
    
    (new World).hello();

You will see that there were no issues when working and the code was bundle successfully. There are some browsers and environments that cannot not use the latest JavaScript. This is where we can use a babel-loader. 


    npm install babel-loader babel-preset-env -D 

Create a .babelrc file and add a reference to the babel-preset-env. 

    {
      presets: ["env"]
    }

Add new key to our webpack module, which will also have a rule that is our loader.

    const path = require('path'); // add this for path context in loader
    
    module.exports = {
      entry: './index.js',
      output: {
        filename: 'bundle.js'
      },
      module: { // new concept, loaders
        rules: [ 
          {
            test: /\.js$/,
            include: path.resolve('./index.js'), // file to transpile
            loader: 'babel-loader', // loaders referenced
            exclude: /node_modules/, // we do not need to transpile other libraries
            query: require('./.babelrc'), // reference to babel rules
          }
        ]
      },
    }
    

Run the webpack CLI and note that the bundle.js is now represented the older ES5 version.


    "use strict";
    var _createClass = function () { function defineProperties(target, props) { for (var i = 0; i < props.length; i++) { var descriptor = props[i]; descriptor.enumerable = descriptor.enumerable || false; descriptor.configurable = true; if ("value" in descriptor) descriptor.writable = true; Object.defineProperty(target, descriptor.key, descriptor); } } return function (Constructor, protoProps, staticProps) { if (protoProps) defineProperties(Constructor.prototype, protoProps); if (staticProps) defineProperties(Constructor, staticProps); return Constructor; }; }();
    
    function _classCallCheck(instance, Constructor) { if (!(instance instanceof Constructor)) { throw new TypeError("Cannot call a class as a function"); } }
    
    var World = function () {
      function World() {
        _classCallCheck(this, World);
      }
    
      _createClass(World, [{
        key: 'hello',
        value: function hello() {
          console.log('it works');
        }
      }]);
    
      return World;
    }();
    
    new World().hello();

Plugins
There are certain things 

React
Create a new file, called index.html, trust me this is going to be great. 

    <!-- index.html -->
    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>React App</title>
    </head>
    <body>
        <div id='root'></div>
        <script src="./bundle.js"></script>
    </body>
    </html>


    // HelloWorld.js
    import React from 'react';
    
    export default class HelloWorld extends React.Component {
      render() {
        return <h1>Hello, World!</h1>;
      }
    }

Udate the index.js to use React code.

    // index.js
    import React from 'react';
    import ReactDOM from 'react-dom';
    import HelloWorld from './HelloWorld';
    
    const root = document.getElementById('root');
    
    ReactDOM.render(<HelloWorld />, root);

[screenshot example]

We now have a working React app. Thanks to webpack for doing the work and babel for getting on JSX on the page