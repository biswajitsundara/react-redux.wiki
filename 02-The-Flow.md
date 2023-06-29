### 1. Setup The Store
```js
import { configureStore } from "@reduxjs/toolkit";

export const store = configureStore({
    reducer: {},
})
```

### 2. Setup Provider
```js
//main.jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import './index.css'
import { store } from './Store.jsx';
import { Provider } from 'react-redux';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
     <Provider store={store}>
    <App />
    </Provider>
  </React.StrictMode>,
)
```

### 3. Setup Cart Slice
* application feature
* create features folder/cart
* create cartSlice.js

```js
import { createSlice } from "@reduxjs/toolkit";

const initialState = {
    cartItems: [],
    amount: 0,
    total: 0,
    isLoading: true
}

const cartSlice = createSlice({
    name: 'cart',
    initialState
});

console.log(cartSlice);

export default cartSlice.reducer;
```