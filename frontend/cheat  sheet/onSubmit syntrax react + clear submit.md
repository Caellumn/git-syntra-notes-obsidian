#react 

```jsx
function App() {

    function handleFormSubmit(event) {
        event.preventDefault();
    }

    return <form onSubmit={handleFormSubmit}>
        <input type="text" name="name" />
        <input type="submit" value="Add" />
    </form>;
}
```

form resetten
```jsx
function handleFormSubmit(event) {
        event.preventDefault();
        setName("")
        setType("")
        setMotivation("")
    }
    return <>
        <form onSubmit={handleFormSubmit} >
```