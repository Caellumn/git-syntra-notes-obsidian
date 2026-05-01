#react #usestate
useState is een const geen let!
useState is een array met 2 waarders
waarde [0]= de waarde die je meegeeft bv useState(5) is dit 5
waarde [1]= een functie

```jsx
const {value,setCounter} = useState(5)
```
moet altijd bovenaan een functie staan en mag nooit in een if/else zitten
```JSX
import { useState } from "react";
const Counter = () => {
  const [counter, setCounter] = useState(5); // altijd bovenaan in een functie zetten en niet in een if/else
  function increment() {
    setCounter(counter + 1);
  }
  function decrement() {
    setCounter(counter - 1);
  }
  function reset() {
    setCounter(0);
  }
  return (
    <>
      <h1>Counter</h1>
      <h2>{counter}</h2>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
      <button onClick={reset}>reset</button>
    </>
  );
};

export default Counter;
```

App.tsx is het hoofdmodel van de app hier laten we alles zien op de pagina
components is voor door te geven welke elementen en functies
use state can local en global gezet worden zie volgende links voor meer info
[[usestate local]]  [[UseState global]]

