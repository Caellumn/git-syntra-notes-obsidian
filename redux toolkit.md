#typescript #redux #reduxtoolkit 
npm i @reduxjs/toolkit voor redux toolkit te instaleren
npm i react-redux

kuis alles op zoals altijd 
npm run dev

maak in src folder Store
map in index.ts
### index.ts
```ts
import {configureStore} from "@reduxjs/toolkit";

const store = configureStore({
reducer:{},
})

export default store
```

### main.tsx

```tsx
import {provider} from 'react-redux'

// rond app wrappen
Provider store={store} // wrappen
app
provider
```
### folder store
maak counterSlice.ts aan

### counterslice.ts

```
const counterSlice = createSlice({
name:'counter',
initialState: {
value:0
},
reducers:{
increment:(state) = {

},
decrement:(state)=> {
state.value -=1;
}
}
})
```
