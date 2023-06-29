Redux is an open-source JavaScript library used to manage application state.
* React Redux lets the components to read data from a Redux store, and dispatch actions to the store to update state.

## 1. Setup Redux Toolkit
* Setup a react project `npm create vite@latest react-redux-project -- --template react`
* Then change to the directory `cd react-redux-project`
* Install the npm dependencies `npm install`
* Install react redux `npm install react-redux`
* Install redux tool kit `@reduxjs/toolkit`

## 2. Setup Redux
* If we want to install only Redux then instead of the above 2 packages, do this
* Install Redux `npm install redux`

## 3. Setup Bootstrap
* This is optional and only for styling.
* If we want boot strap styling then install `npm i react-bootstrap bootstrap`
* For routing demo we need react router `npm i react-router-dom`

## 4. Setup DevTools Extension
* Go to [Chrome Webstore](https://chrome.google.com/webstore/category/extensions) in chrome browser
* Search for `redux dev tools` extension and install it.
* Install the extension with solar system like logo.
* It helps to view/analyze the state changes.

## 5. RTK Eco System

#### Redux Toolkit Library (@reduxjs/toolkit)
It internally consists of below libraries
* redux (core library, state management)
* immer (allows to mutate state)
* redux-thunk (handles async actions)
* reselect (simplifies reducer functions)

#### React-redux (react-redux)
* Redux can work with any JavaScript application not just react
* This library connects our app to redux

Reference
* https://redux-toolkit.js.org/
* https://react-redux.js.org/introduction/getting-started
* SVG Icons from https://heroicons.com/
