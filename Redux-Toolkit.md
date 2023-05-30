Redux Toolkit (RTK) a popular state management library for JavaScript applications
* It's an official package provided by the Redux team to simplify the process of working with Redux.
* Toolkit is built on top of Redux and aims to make common Redux use cases easier to implement and manage.
* It provides a set of utilities, abstractions, and conventions that help developers write Redux code more efficiently and with less boilerplate.

Some key benefits are below

### 1. Redux Toolkit's `configureStore`:
* It provides a simplified way to create a Redux store with sensible defaults. 
* `configureStore` automatically sets up the Redux store with essential middleware
* such as `Redux Thunk` for handling asynchronous actions, and allows for additional customization.

### 2. Immutability Handling:
* Redux Toolkit internally uses the `immer` library to handle immutability in a simpler way. 
* You can write "mutating" code that directly modifies the state, 
* and immer takes care of creating the new state object for you.

### 3. Slice Reducers:
* Redux Toolkit introduces the concept of "slices" which contain both the reducer and the actions related to a specific feature or part of your application. 
* This helps organize your code and reduces the amount of boilerplate required.

### 4. Automated Action and Reducer Generation:
* By using `createSlice` from Redux Toolkit, you can define reducers and actions with less code. 
* It generates action creators and action types automatically based on the provided reducer functions, 
* reducing manual setup and potential mistakes.

### 5. DevTools Extension Integration:
* Redux Toolkit integrates with the Redux DevTools Extension which provides a powerful debugging tool 
* for inspecting and time-traveling through the state changes in your application.


***

Some key differences between react & redux