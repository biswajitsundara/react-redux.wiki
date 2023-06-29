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
* We will see in the console the `cartSlice` object that has a function named `reducer`
* We will also see the function accepts two arguments - `state` & `action`

### 4. Access Store Value
* Create components/Navbar.jsx

```js
import { CartIcon } from "../icons";
import { useSelector } from "react-redux";

const NavBar = () => {
  //console.log(useSelector((store)=> console.log(store)) );
  const { amount } = useSelector((state) => state.cart);
  return (
    <nav>
      <div className="nav-center">
        <h3>redux toolkit</h3>
        <div className="nav-container">
          <CartIcon />
          <div className="amount-container">
            <p className="total-amount">{amount}</p>
          </div>
        </div>
      </div>
    </nav>
  );
};

export default NavBar;
```
### 5. Setup Cart
* cartSlice.jsx
```js
import cartItems from "../../CartItems";

const initialState = {
    cartItems: cartItems, //add data to the initial state
    amount: 0,
    total: 0,
    isLoading: true
}
```
* create `CartContainer.jsx` and `CartItem.jsx`
* CartContainer.jsx
```js
import { useSelector } from "react-redux";
import CartItem from "./CartItem";

const CartContainer = () => {
  const { cartItems, total, amount } = useSelector((state) => state.cart);

  console.log(cartItems);

  if (amount < 1) {
    return (
      <section className="cart">
        <header>
          <h2>Your Bag</h2>
        </header>
        <h4 className="empty-cart">is currently empty</h4>
      </section>
    );
  }
  return (
    <section className="cart">
      <header>
        <h2>Your Bag</h2>
      </header>
      <div>
        {cartItems.map((item) => {
          return <CartItem key={item.id} {...item} />;
        })}
      </div>
      <footer>
        <hr />
        <div className="cart-total"></div>
        <h4>
          Total : <span>${total}</span>
        </h4>
      </footer>
      <button className="btn clear-btn">Clear Cart</button>
    </section>
  );
};

export default CartContainer;
```
* CartItem.js
```js
import { ChevronDown, ChevronUp } from "../icons";

const CartItem = ({ id, img, title, price, amount }) => {
  return (
    <article className="cart-item">
      <img src= {img} alt= {title} />
      <div>
        <h4>{title}</h4>
        <h4 className="item-price">{price}</h4>
        <button className="remove-btn">remove</button>
      </div>
      <div>
        <button className="amount-btn">
            <ChevronUp />
        </button>
        <p className="amount">{amount}</p>    
        <button className="amount-btn">
            <ChevronDown />
        </button>
      </div>
    </article>
  );
};

export default CartItem;
```
### 6. First Reducer
* CartSlice.jsx
* Immer library
```js
const cartSlice = createSlice({
    name: 'cart',
    initialState,
    reducers: {
        clearCart: (state) => {
            state.cartItems = [];
        }
    }
});
export const {clearCart} = cartSlice.actions;
```