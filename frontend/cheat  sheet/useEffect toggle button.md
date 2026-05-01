#react #usestate 
we kunnen een object aanpassen 
maar een aangepaste opbject kan je terug aanpassen zie hieronder
```js

import {useState} from "react";
import {createRoot} from "react-dom/client";

function OrderInsurance() {
    const [order, setOrder] = useState({
        id: 1,
        items: [1, 4, 10]
    });
//zet een extra atribuut insurance met basic bij orde
     function handleAddClick() {
        setOrder({
            ...order,
            insurance: "basic"
        });
    }

  //haalt van insurance eruit
  //insurance staat eerst en daarna pakken we de rest
  //en zetten we order terug op modifiedOrder met de originele attributen
    function handleRemoveClick() {
        const {insurance, ...modifiedOrder} = order;
        setOrder(modifiedOrder);
    }

    return <div>
        <h1>Your order</h1>
        {order.insurance ? <p>Order is insured</p> : <p>Order is not insured</p>}
		<button onClick={handleAddClick}disabled={order.insurance === "basic"}>Add insurance</button>
        <button onClick={handleRemoveClick}disabled={order.insurance === undefined }>Remove insurance</button>
    </div>;
}

  

createRoot(document.querySelector("#react-root")).render(<OrderInsurance />);
```