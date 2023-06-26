### 1. Redux Toolkit Library
It consists of few libraries
* redux (core library, state management)
* immer (allows to mutate state)
* redux-thunk (handles async actions)
* reselect (simplifies reducer functions)

### 2. React Dev Tools
React Devtool helps to see the states.

### 3. React-redux
* Redux can work with any JavaScript application not just react
* This library connects our app to redux


***
### 1. Setup The Store
```js
import { configureStore } from "@reduxjs/toolkit";

export const store = configureStore({
    reducer: {},
})
```