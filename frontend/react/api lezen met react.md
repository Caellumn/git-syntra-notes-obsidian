#react #api #typescript #useeffect #usestate
om een type te maken vanuit data van een api 
kopieer een object
ga naar https://app.quicktype.io/
en lees daar het object uit interface kan je meer met doen tov type maar werkt hetzelfde
aleen kan je die mergen achteraf
```tsx
interface Welcome {
  strDrink: string;
  strDrinkThumb: string;
  idDrink: string;
}
```


een async functieon get cocktails vertrouw ai niet want de url zal niet altijd juist zeker copy paste van de browser.
de if else in de functie is om zeker altijd een array te krijgen want de api geeft niet altijd een array 

```tsx
async function getCocktails() {
    const response = await fetch(
      "https://www.thecocktaildb.com/api/json/v1/1/filter.php?i=Lemon"
    );
    const data = await response.json();
    if (typeof data.drinks === "string") {
      return [];
    } else {
      return data.drinks;
    }
  }
```


``` tsx

const EffectComponent= () {
const [counter,setCounter] = useState(0);
useEffect(() =>{

})
}

```

customs hooks kan je ook maken maar ook online vinden op de site
https://usehooks.com/

#localstorage
## local storage storen

we kunnen ook aleen maar strings opslagen in localstorage
maximum capacitei is 5MB
localStorage.SetItem zorgt ervoor dat het in localStorage opgeslagen is
dus in onderstaand voorbeeld elke keer dat random aangepast wordt slagen we dit op in local storage

de "random" is de key in local storage en de variable random is de huidige waarde van de useState
```jsx
import {useState, useEffect} from "react";

function App() {
    const [random, setRandom] = useState(Math.random());

    useEffect(() => {
        // every time the value of random changes, save it to localStorage:
        localStorage.setItem("random", random);
    }, [random]);

    return <button onClick={() => setRandom(Math.random())}>Re-render</button>;
}
```

wanneer we arrays of objecten willen omzetten naar een string
```jsx
gebruiken we JSON.stringify(random)
```

om dit terug om te zetten gebruiken we 
```jsx
JSON.parse(random)
```

## terug uit localStorage halen

als we items uit een local storage halen kan het zijn dat die nog niet bestaat en dus null teruggeeft
dus zetten we die om in een lege array, dit kan op 3 manieren
een if statement of ternary of coalescing operator
```javascript
// using an if condition
let value = []; // default value
if (localStorage.getItem("key-here")) {
    value = localStorage.getItem("key-here");
}

// OR: using the ternary operator
const value = localStorage.getItem("key-here") !== null ? localStorage.getItem("key-here") : [];

// OR: using the nullish coalescing operator
const value = localStorage.getItem("key-here") ?? [];
```

om dit te gebruiken via useState geeft performance issues omdat het gaat oproepen elke keer het component rerendered
```jsx
import {useState} from "react";

function App() {
    // do NOT use this (for performance reasons)
    const [state, setState] = useState(localStorage.getItem("some-state"));
}
```

om dit op te lossen doen we een "lazy initial state"
we geven een functie mee en doen daar de localstoragegetItem() in
dit zorgt er voor dat het enkel bij de "initial" render gebeurd
```jsx
import {useState} from "react";

function App() {
    // use this 👍
    const [state, setState] = useState(() => localStorage.getItem("some-state"));
}
```

hieronder het verschil tussen de 2
```javascript
// before (fout)
const [state, setState] = useState(localStorage.getItem("some-state"));
// after (juist)
const [state, setState] = useState(() => localStorage.getItem("some-state"));
```

wanneer je geen functie meegeeft heeft react geen keuze om het elke keer te rerenderen
maar wnr je een functie meegeeft voert die het aleen maar uit bij de eerste keer
omdat het maar 1 regel is hoef je geen volledige functie neer te schrijven

maar het kan ook op deze manier

```javascript
// before
const [state, setState] = useState(localStorage.getItem("some-state"));
// after
const [state, setState] = useState(() => localStorage.getItem("some-state"));
```

om arrays uit local storage te halen

```jsx
import {useState, useEffect} from "react";

function App() {
    const [array, setArray] = useState(() => {
        return JSON.parse(localStorage.getItem("key-here"));
    });

    useEffect(() => {
        localStorage.setItem("key-here", JSON.stringify(array));
    }, [array]);
}
```