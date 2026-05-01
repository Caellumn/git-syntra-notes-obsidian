#react #usestate 

1. hardcoded
2. props
3. localState
4. lifted state + pass via props (nadeel veel componenten doorgeven = propdrilling)
app.tsx
```tsx
import { Person } from "./components/Person";
import { useState } from "react";
import "./App.css";
function App() {
  const [name, setName] = useState<string>("vincent");
  return (
    <>
      <Person name={name} setName={setName} />
    </>
  );
}
export default App;
```

person.tsx
```tsx
// import { useState } from "react";
export const Person = ({ name, setName }) => {
  //   const [name, setName] = useState<string>("vincent");
  return <h1>{name}</h1>;
};
export default Person;
```

App (cart,setCart)
<Products /> [{},{},{}] + loading + error ====> local state
<Cart cart = {cart} >
<cart icon/>


App cart + setCart (global State)
addtoCart = (id,name,img)=>setCart([...cart],{}])
removeCart = (id) => setCart(cart.filter(cart => cart.id!=id))
adjustQuantity = (id,newQ) => setCart(cart.map(...))

<Products addToCart = {addToCart} /> [{},{},{}] + loading + error ====> local state
<Cart cart={cart} removeCart = {removeCart} adjustQuantity={adjustQuantity}/>
<cartButton cart={cart.reduce((acc,el)=>acc+el.q,0}/> => <button> icon (5) </button>

.5 context
extra map in src met 2 files (person/Person kan je aanpassen)
personContext.ts
PersonContextProvider.tsx

6. componenten doorsturen via children