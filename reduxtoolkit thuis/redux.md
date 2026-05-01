## terminal commands
npm i redux
npm i react-redux
npm i @reduxjs/toolkit
npm i redux-logger @types/redux-logger (voor debugging)

## store.ts

maak een folder "store"
maak een file in die folder store.ts
```tsx
import{configureStore} from "@reduxjs/toolkit"
export const store = configureStore({
reducer:{}
})
```

## main.tsx
onder import ReactDOM from "react-dom"
import {Provider} from "react-redux"
improt {store} from "./app/store"

rond de app wrapen we de provider

```tsx
reactDom.render(
<React.StrictMode>
<Provider store={store}>
<App/>
</Provider>
</React.StrictMode>,
document.getElementById("root)
);
```

## slices aanmaken
voor een slice file  te maken

maak altijd een interface aan
 een een const initial state met het type dat je aanmaakt
 een de slice zelf
 (je kan ook types importeren)
bv 

de create slice heeft altijd een naam, een initialState en reducers:{}

```tsx
import {createSlice} from "@reduxjs/toolkit"
export interface CartState{
items:{[productID:String]:number}
}

const initialState: CartState  = {
items:{}
}

const cartSlice = createSlice({
name: "cart",
initialState,
reducers:{}
})

export default cartSlice.reducer
```

ga terug naar de **store.ts of index.ts**

en import de reducers
op deze manier kunnen we alle types van de reducers typeren via RootState

```tsx
import{configureStore} from "@reduxjs/toolkit"
import cartReducer from ".../cartSlice"

export const store = configureStore({
reducer:{cart:cartReducer,andere reducers}
})

//////////////////////////////////////////////////////////
dit is ook een manier
//////////////////////////////////////////////////////////
import { createStore, combineReducers, applyMiddleware } from "redux";
import counterReducer from "./counterSlice";
import logger from "redux-logger";
import todosReducer from "./todosSlice";
import themeReducer from "./themeSlice";

// Define the root reducer using combineReducers with explicit typing
const rootReducer = combineReducers({
  counterSlice: counterReducer,
  todosSlice: todosReducer,
  themeSlice: themeReducer,
});

// Define RootState type from the rootReducer
export type RootState = ReturnType<typeof rootReducer>;

export default store;


```
