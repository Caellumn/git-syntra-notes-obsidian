#react 
door value mee te geven aan "input" kunnen we de text aanpassen in react bij een input veld
door de onChange event gaat react telkens de waarde die de gebruiker ingeeft  ' name' telkens rerenderen
```jsx
import {createRoot} from "react-dom/client";
import {useState} from "react"

function App() {
    const [name,setName] = useState("")
    return <>
        <input type="text" name="name" value={name} onChange={event => setName(event.target.value)} />
        <p>Hello {name}</p>
    </>;
}

createRoot(document.querySelector("#react-root")).render(<App />);
```

## submitting zonder rerender
de preventDefault zorgt ervoor dat de pagina niet refreshed
```jsx
function handleFormSubmit(event) {
        event.preventDefault();
    }
    
return <form onSubmit={handleFormSubmit}>
        <input type="text" name="name" />
        <input type="submit" value="Add" />
    </form>;
```

## labeling forms
ipv for gebruiken we htmlFor
```jsx
<form>
    <label htmlFor="login-email">Email: </label>
    <input type="email" id="login-email" placeholder="alex@email.com" />

    <label htmlFor="login-password">Password: </label>
    <input type="password" id="login-password" placeholder="Password" />

    <input type="submit" />
</form>
```