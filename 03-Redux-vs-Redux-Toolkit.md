Here are the key differences between Redux and Redux Toolkit

### 1. Boilerplate Reduction:
* Redux Toolkit is designed to reduce the amount of boilerplate code needed to set up and work with Redux. 
* In Redux we need to create the `reducers` and `creators` separately and lots of boiler plate code
* In Redux tool kit, the `createSlice` function that comes handy to replace `create action` and `create reducer` function with a single function.

### 2. Immutability Handling:
* Redux Toolkit internally uses the `Immer.js` library to handle immutability in a simpler way.
* In Redux we need to manually handle and change the state immutably
* With Redux Toolkit, you can write "mutating" code that directly modifies the state
* and immer takes care of creating the new state object for you. 

### 3. Simpler Store Configuration:
* Redux Toolkit introduces the `configureStore` function, which offers a simplified way to create a Redux store with sensible defaults.
* Configuring a Redux store is too complicated
* Redux Toolkit automatically sets up the store with essential middleware such as `Redux Thunk` 
* for handling asynchronous actions, and enables additional customization options.

### 4. Integration with DevTools Extension:
* In Redux we have to configure the dev tools extension explicitly
* Redux tool kit provides automatic support for Redux Dev tools extension

### 5. Handling Async Code
* In Redux lots of code need to be written to handle asynchronous calls.
* Handling error code was also manual
* Redux tool kit has `createAsyncThunk ` to make asynchronous calls.

### 6. Class/Function Based
* Redux is a class based implementation
* Redux toolkit is functional implementation with Typescript and supports hooks.


<br><br>Reference
* [Redux Official](https://redux.js.org/)
* [Redux Toolkit](https://redux-toolkit.js.org/)