#react #api #fetch
vroeger deden we dit maar vanaf react 18 gebruiken we SWR
eerst laten we zien hoe dit vroeger werdt gedaan.

standaard code om te fetchen

```javascript
fetch(URL)
.then(response => response.json())
.then(data => {
    console.log(data);
});
```
4 dingen waar we op moeten letten

	1.fetch() return een promise dus meten we .then() uitvoeren (thenable zoals david zegt)
	2.the response die we terugkrijgen van fetch is een algemense response daarom willen we het converteren in een JSON object door response.json() uit te voeren
	3.response.json() geeft ook terug een promise die moeten TERUG waarmaken met .then()
	4. daarna consolelog(data) omdat elke api anders is opgebouwd


## linking it to state

```jsx
import {useEffect, useState} from "react";

function App() {
    const [users, setUsers] = useState();

    useEffect(() => {
        fetch("https://react-tutorial-demo.firebaseio.com/users.json")
        .then(response => response.json())
        .then(data => {
            console.log(data); // keep it for debugging
            setUsers(data);
        });
    }, []);
}
```


dit voorbeeld mag NIET GEBRUIKT WORDEN 
dit geeft een infinite loop omdat dit op elke rerender is omdat er geen ```[]``` meegegeven is achteraan


```jsx
import {useState, useEffect} from "react";

function App() {
  const [state, setState] = useState(Math.random());
  
  useEffect(() => {
    fetch("https://react-tutorial-demo.firebaseio.com/users.json")
    .then(response => response.json())
    .then(data => {
      console.log(data);
      setState(data); // !!! ❌ this creates an infinite loop in this example !!!
    });
  }); // !!! because the effect runs on every re-render !!!
}
```

## Logical && operator

onderstaande geeft een error omdat de data nog niet opgehaald is
de erros zal zijn Cannot read property of 'map' of undefined
je wilt eigenlijk alles renderen behalve de map

```jsx
import {useState, useEffect} from "react";

function App() {
    const [users, setUsers] = useState();

    useEffect(() => {
        fetch("https://react-tutorial-demo.firebaseio.com/users.json")
        .then(response => response.json())
        .then(data => {
            setUsers(data);
        });
    }, []);
    
    // This will throw an ERROR
    return <>
        <h1>Users</h1>
        <ul>
            {users.map(user => <li key={user.id}>{user.name}</li>)}
        </ul>
  </>
}
```
 dit gaat wel werken vanwegen de && operator
 omdat users undefined is gaat het niet verder en rendered het aleen een lege ul
 daarna als users geladen is zal het alles laden
```jsx
import {useState, useEffect} from "react";

function App() {
    const [users, setUsers] = useState();

    useEffect(() => {
        fetch("https://react-tutorial-demo.firebaseio.com/users.json")
        .then(response => response.json())
        .then(data => {
            setUsers(data);
        });
    }, []);
    
    // this will work without breaking 👍
    return <>
        <h1>Users</h1>
        <ul>
            {users && users.map(user => <li key={user.id}>{user.name}</li>)}
        </ul>
  </>
}
```

## showing things untill you get data

onderstaande data zet state "loading" op true
indien loading op true staat 
na een catch kan je ook .finally meegeven
zowel na de try als na de catch gaat hij zoiezo naar finally en zet hij de loader op false!
```jsx
import React, {useEffect, useState} from "react";
import {createRoot} from "react-dom/client";

function App() {
    const [users, setUsers] = useState();
    const [loading,setLoading] = useState(true)

    useEffect(() => {
        fetch("https://react-tutorial-demo.firebaseio.com/users.json")
        .then(response => response.json())
        .then(data => {
            console.log(data);
            if (data) {
                setUsers(data);
            }
        }).catch(error =>{
            console.log(error)
        }).finally(()=>{
            setLoading(false);
        })
    }, []);

    if(loading ===true){
        return <p>loading the data
    }

    return <>
        <h1>Users</h1>
        <ul>
            {users && users.map(user => <li key={user.id}>{user.name}</li>)}
        </ul>
    </>;
}

createRoot(document.querySelector("#react-root")).render(<React.StrictMode><App /></React.StrictMode>);
```

we kunnen die ook in een functie steken zoals voor een knop want daar zal meestal een fetch gegeven voor worden dan zetten we de state voor de boolean in de functie
en daarna de fetch zoals hierboven ZONDER useEffect
op de click gaat hij de fetch uitvoeren maar zal ook disabled zijn zodat de user niet meerdere malen kan klikken

```jsx
import React, {useState,useEffect} from "react";
import {createRoot} from "react-dom/client";

function App() {
    const [users, setUsers] = useState();
    const [loading,setLoading]=useState(false)

    function handleOnClick(){
      setLoading(true)
      fetch("https://react-tutorial-demo.firebaseio.com/users.json")
        .then(response => response.json())
        .then(data => {
            console.log(data);
            if (data) {
                setUsers(data);
            }
        }).catch(error =>{
            console.log(error)
        }).finally(()=>{
            setLoading(false);
        })
    }

    return (<>
        <button disabled={loading} onClick={handleOnClick}>Load users</button>
        <h1>Users</h1>
        <ul>
            {users && users.map(user => <li key={user.id}>{user.name}</li>)}
        </ul>
    </>);

}

createRoot(document.querySelector("#react-root")).render(<React.StrictMode><App /></React.StrictMode>);
```

fetchen bij onChange
maak een if statement in the useEffect om te zien of er (in dit geval currency) aanwezig is 


```jsx
import React, {useState,useEffect} from "react";
import {createRoot} from "react-dom/client";

function CurrencyConversion() {
    const [currency, setCurrency] = useState("");
    const [rate, setRate] = useState("");
    const [loading,setLoading]=useState(false)

    useEffect(()=>{
        if(currency){
            console.log(`${currency} dont know what this logs`)
        setLoading(true)
        fetch(`https://react-tutorial-demo.firebaseio.com/currencies/${currency}.json`)
        .then(response => response.json())
        .then(data =>{
            console.log(data)
            if(data){
                setRate(data);
            }
        }).catch(error =>{
            console.log(error)
        }).finally(()=>{
            setLoading(false);
        })
      }},[currency])

    function handleCurrencyChange(event) {
        setCurrency(event.target.value);
    }

    return <>
        <h2>Currency rates</h2>
        <select disabled={loading} onChange={handleCurrencyChange}>
            <option value="">Select a currency</option>
            <option value="usd">USD</option>
            <option value="eur">EUR</option>
            <option value="cad">CAD</option>
        </select>

        <h3>1 {currency.toUpperCase()} = {rate} USD</h3>
    </>;
}

createRoot(document.querySelector("#react-root")).render(<React.StrictMode><CurrencyConversion /></React.StrictMode>);
```

de async await manier is op deze manier
goed op de haakjes letten (het zijn er wel wat -.-")

```jsx
import {useEffect, useState} from "react";

function App() {
    const [users, setUsers] = useState();
    const [isLoading, setIsLoading] = useState(true);

    useEffect(() => {
        (async () => {
          try {
            const response = await fetch("https://react-tutorial-demo.firebaseio.com/users.json")
            const data = await response.json();
            setUsers(data);
          } catch (error) {
              console.log(error)
          } finally {
            setIsLoading(false)
          }
        })()
    }, []);

    return null
}
```


## fetchen bij posten
steek de fetch mee in de handleForSubmit function
met een post optie
```jsx

import React, {useState,useEffect} from "react";
import {createRoot} from "react-dom/client";

function GradeForm() {
    const [grade, setGrade] = useState(0);
    function handleFormSubmit(event) {
        event.preventDefault();

        fetch("https://api.learnjavascript.online/demo/react/grades", {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify({grade: grade})
        })
        .then(response => response.json())
        .then(data => {
            console.log("Grade added");
            console.log(data);
        });
    }
    return (
        <form onSubmit={handleFormSubmit}>
            <input type="number" value={grade} name="grade" onChange={event => setGrade(event.target.value)} placeholder="Enter the grade" />
            <input type="submit" />
        </form>
    );
}

createRoot(document.querySelector("#react-root")).render(<React.StrictMode><GradeForm /></React.StrictMode>);
```
## swr 
#swr
om te instaleren gebruik "npm i swr"
onderstaande geeft in de console de data terug
swr heeft 3 components
	1.de key(de url)
	2.de fetcher
	3.options (optioneel) (www.swr.vercel.app/docs/api) maar hier kan je parameters aanpassen
swr geeft altijd 4 dingen terug
	1.data
	2.error
	3.isLoading
	4.isValidating


```jsx
import useSWR from "swr";
import "./App.css";

function fetcher(url){
return fetch(url).then((response)=> response.json())
}

function app()
	const {data} = useSWR("link"),fetcher,options
	);

	const users = data
return <>

	<h1>Users</h1>
	<button>create user</button>
	<ul>
		{users && users.map((user)=> <li key={user.id}>{user.name}</li>)}
	</ul>
</>
```


```jsx
import useSWR from "swr";
import useSWRMutation from "swr/mutation"
import "./App.css";

function fetcher(url){
return fetch(url).then((response)=> response.json())
}

function postFetcher(url,{args}){
return fetch(url,{
method:"POST",
body:JSON.stringify(args),
}).then((response)=>response.json())
}


function app()
	const {data} = useSWR("link"),fetcher,options
	);
const users = data
const {trigger} = useSWRMutation("another link",postFetcher)

function handleOnclick(){
trigger()
}
return <>

	<h1>Users</h1>
	<button onCLick={handleOnCLick}>create user</button>
	<ul>
		{users && users.map((user)=> <li key={user.id}>{user.name}</li>)}
	</ul>
</>
```
