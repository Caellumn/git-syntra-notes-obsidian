#react

basis react
dit vervangt react.createElement ("p",{},"wat tekst") // wat tekst is een kind van de p
dus als je iets in het vet wilt zou dit dan ("p",{}, <strong>wat tekst <strong/>)
```jsx
function Message({msg}){
return <h2> {msg}</h2>
}
functionApp{
return <div>
<header>Welcome </header>
<main>

<Message msg="Hallo ik ben een message1" />
<Message msg="Hallo ik ben een message2" />
<Message msg="Hallo ik ben een message3" />
</main>
<footer> all rights resreved</footer>
}
```