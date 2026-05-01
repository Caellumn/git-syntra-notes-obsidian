#arrays #react 
## array kopieren
 dit hoe een je een copy van een array maakt
```jsx

function attachUserType(user, type) {
const objCopy = {...user,type}
return objCopy
}
```
 .push doen we niet 
## adding data to an aray
 
om aan het copy nieuwe data toe te voegen 
user heeft een naam en datum, zo passen we de data aan 
we kunnen ook nieuwe data toevoegen op die manier zo kunnen we bv een passwoord toevoegen en de user een admin
```jsx
function attachTimestamps(user) {
const copyWithAdjustedDataUser ={...user,age:18}
const NewDataAddedToUser = {...user,password:blabla,type:"admin"}
return copyUser;
}
```
## data uit array halen
om data uit een array te halen 
door newData te gebruiken kunnen  in de nieuwe const houden we enkel nog id en count over
```javascript
const data = {
    id: 1,
    grades: [10, 14, 8],
    count: 3,
    course: "react"
}
// Immutably remove: grades & course
const {grades, course, ...newData} = data;
console.log(newData); //{id: 1, count: 3}
```
we kunnen er ook functies van maken zodat we altijd hetzelfde eruit halen

```jsx
function removeId(user) {
    const {id,...rest}= user;
    return rest
}
```

## playing with true or false 

we weten hoe we useState moeten gebruiken
met use state kunnen we indien een element een boolean bevate met the ' ! ' operator deze veranderen telkens er op de knop gedrukt wordt zal het thema aangepast worden
```jsx
import {useState} from "react";
import {createRoot} from "react-dom/client";

function App() {
    const [settings, setSettings] = useState({
        title: "Content here",
        darkTheme: true
    });
    function toggle  (){
       setSettings({
            ...settings,
            darkTheme: !settings.darkTheme
        });
    }

    const className = settings.darkTheme ? "dark" : "light";

    return <div className={className}>
        <h1>{settings.title}</h1>
        <button onClick={toggle} >Toggle theme</button>
    </div>;
}
createRoot(document.querySelector("#react-root")).render(<App />);
```

## elementen aanpassen
```jsx
 function clickIncrementButton (){
        setUser({...user,age:user.age+1})
    }
    
    return <div>
        <p>{user.firstName} is {user.age} years old.</p>
        <button  onClick={clickIncrementButton} >Increment age</button>
    </div>;
```

## adding and removing from array
we kunnen ook uiteraard het toevoegen en verwijderen combineren
the handleaddclick functie zet de basic verzekering 
de SetOrder zet er extra insurance bij
de handleRemoveClick
halen we insurance uit de array en geven we terug de aangepaste array(modifiedOrder)
```jsx

function OrderInsurance() {
  const [order, setOrder] = useState({
    id: 1,
    items: [1, 4, 10],
  });
  
function handleAddClick() {
    setOrder({
      ...order,
      insurance: "basic",
    });
  }

  function handleRemoveClick() {
    const { insurance, ...modifiedOrder } = order;
    setOrder(modifiedOrder);
  }
  
   return (
    <div>
      <h1>Your order</h1>
      {order.insurance ? <p>Order is insured</p> : <p>Order is not insured</p>}
      <button onClick={handleAddClick} disabled={order.insurance === "basic"}>
        Add insurance
      </button>
      <button
        onClick={handleRemoveClick}
        disabled={order.insurance === undefined}
        >
        Remove insurance
      </button>
    </div>
  );
}
createRoot(document.querySelector("#react-root")).render(<OrderInsurance />);
```