#react #useeffect 

useEffect heeft als eerste paramater een functie
syntax : 
```tsx
useEffect(() => {
        document.title = `${times} times`
    })
```

cleanup!!
"'"&
  ```ts
   useEffect(() => {
        document.title = "Welcome";
      const timeOutId = setTimeout(() => {
            document.title = "Still there?";
        }, 1_000);
         return () =>{clearTimeout(timeOutId)}
    }
```

cleanup event listener

```tsx
   function handleScrollEvent(event){
console.log(window.scrollY);
    }
    useEffect(() => {
        window.addEventListener("scroll", handleScrollEvent);
        return () =>{window.removeEventListener("scroll",handleScrollEvent)}
    });
```

useEffect dependencies
door counter mee te geven als 2de parameter (dependency) gaat useEffect aleen maar in effect als counter aangepast wordt of de eerste keer gerendered wordt.
vaak geeft men ook een lege array mee zodat er maar 1x het effect gebruikt wordt.
```jsx
import {useState, useEffect} from "react";

function App() {
    const [counter, setCounter] = useState(0);

    useEffect(() => {
        console.log("effect is running");
    }, [counter]);

    return <button onClick={() => setCounter(prev => prev + 1)}>Click me</button>;
}
```

