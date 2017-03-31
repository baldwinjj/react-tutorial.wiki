# Prerequisites

* Install NodeJS
* Install Git 

# Get the Code

Clone the code in the boilerplate branch from Github.

`git clone https://github.com/baldwinjj/react-tutorial.git --branch boilerplate`

Navigate into the project directory

`cd react-tutorial`

# Tutorial

In this stage we will get familiar with the boilerplate code for this React-Redux project. React, by nature, is an unassuming library. Therefore, this is by no means the only way to set up a React application. Furthermore, this tutorial is meant to give an overview of the tools used and will not be comprehensive. We will provide links for further exploration if the reader desires.

## NPM and package.json

In the root of the `react-tutorial` directory, you will find a file called `package.json`. This file contains all of the metadata for your project in a json object. There are two fields for dependencies, `devDependencies` and `dependencies`. They contain a list of all the libraries the project needs in order to run. To get started, we need to install all of these dependencies. We will use the [Node Package Manager (NPM)](https://docs.npmjs.com/) to make our installations. NPM is installed by default when you install [NodeJS](https://nodejs.org/en/). It contains commands for downloading JavaScript code from an [online registry](https://www.npmjs.com/).

Install your dependencies by running the following command in the project root:

`npm install`

NPM knows to look in the package.json file for the dependencies to be installed. It retrieves each dependency from the public registry and places the files in a directory called `node_modules`. If you look in `node_modules` you will see lots of packages installed, lots more than were listed in `package.json`. This is because these modules have their own dependencies listed in their own `package.json` files. As an exercise, try to find the react module's `package.json`.  

## Running the Code

You may have noticed that our `package.json` file contains a scripts field. These are user defined scripts that can be run with NPM. Let's try one out!

Type the following in your root directory:

`npm start` 

This builds your code and starts a local development server at [localhost:8080](http://localhost:8080/). Navigate to localhost:8080 in your preferred browser and you should see "Hello, World" displayed across the screen. Congrats, you have run your first React application!

## What Just Happened?

The key to this magic is in the [Webpack Module Bundler](https://webpack.github.io/). A bundler compiles little pieces of JavaScript code into one (or more) JavaScript files. To see what I mean, look in `./dist/`. _dist_ stands for _distribution_. This is where Webpack puts our compiled code. You won't see any JavaScript in there now because the dev server doesn't actually do a full build, it just serves the code from memory. 

Type the following to build the Webpack project:

`npm run build`

Now if you navigate into `./dist/` you should see a file called `bundle.js`. If you open it, it might seem much bigger than our "Hello, World" application warrants. This is because all of our dependencies have been modularized by Webpack and placed in `bundle.js` alongside our code. This is not really compilation because the code is still JavaScript - it's just computer generated JavaScript. If you do a keyword search for "Hello, World", you can find where our code has been generated. However, you rarely need to look into the bundle files produced by Webpack. 

To observe the first benefit of Webpack, let's open `./dist/index.html`. Remember how many dependencies we had listed in `node_modules`? If this were a traditional web application, every one of those dependencies would need to be listed in a script tag in `index.html`. What's more, those dependencies would need to be carefully placed in the proper order so that each script was below its own dependencies. In `index.html` we see that there is only one script pointing to `bundle.js`.

Webpack doesn't just throw code together, it also processes it. This is where Webpack becomes really powerful. Because it's up to browser companies when and how to implement JavaScript specifications, new features of JavaScript are not always unanimously supported. Therefore developers must carefully choose the language features they use to keep browsers compatible. [Babel](https://babeljs.io/), compiles syntax from the most recent version of JavaScript, ES2015 (or ES6), into syntax that is more widely supported. In this tutorial, Webpack is set up to automatically run Babel on all of our JavaScript code. You can observe this by opening `./webpack.config.js`. If you scan the configuration object, you should see a section that looks like this:

```
  module: {
    rules: [
      {
        test: /\.js$/,
        use: [
          'babel-loader',
        ],
        exclude: /node_modules/
      },
      ...
    ],
  },
```

The regex is telling Webpack to look for .js files and load them with babel-loader. You might also notice that the loader below `babel-loader` seems to be searching for .css files. This is because Webpack can compile file formats other than JavaScript too!

## React

In the configuration object found in `./webpack.config.js` you should see a key called _context_. This is where we tell Webpack to look for our source code. _entry_ is where we tell Webpack what files to start traversing the dependency tree from. Here, we're only interested in `index.js`. If we navigate to `./src/index.js` we find the root of our React project. In the first two lines we import react and render from react-dom. Import statements are another thing that Webpack makes possible. 

```
import React from 'react';
import {render} from 'react-dom';
```

React is a UI library that makes it possible to write your own reusable components. These components are defined using a language called JSX which is a hybrid of JavaScript and XML. It essentially allows us to define tags in XML alongside JavaScript code. This makes the created tags very similar to standard HTML tags.

In the below code, we import a component called _AppContainer_ and a component called _App_. Then we configure the XML so that App is a child of AppContainer. We use react-dom's render method to render AppContainer in the div with the "root" id in `index.html`. The render method only needs to be called once at the root of the React component hierarchy. _AppContainer_ is required to run the Webpack development server, but _App_ was defined by us. Our entire application will be built within this component.

```
import { AppContainer } from 'react-hot-loader';
import App from './components/App';

render(
  <AppContainer>
    <App/>
  </AppContainer>,
  document.getElementById('root')
);
```

If we navigate to _App_ in  `./src/components/App.js`, we find the code that defines our "Hello, World" application.

```
import React from 'react';

const App = () => (
  <div>
    <h1>Hello, World</h1>
  </div>
);

export default App;
```

This code imports React (which will be necessary for each file that contains a React component). Then it defines a function called _App_ which returns XML to describe the _App_ component. This is called a functional component in React, and it is one of several ways to define a React component. Finally, _App_ is exported which makes it available to be imported and rendered in `./src/index.js`. Try it out! Change the text in `App.js` to make it say something different. If you have your development server running, it should automatically reload the page when you save your changes.


