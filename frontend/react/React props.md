#react #props

in file components
```jsx
const Message = (props) => {
  console.log(props);
  return <h4>{props.txt}</h4>;
};

export default Message;
```
in app.jsx
txt of nr kan oftewel in een object zitten of via een string

```jsx

function App() {

  return (
    <>
      <h1>test</h1>
      <h2>nog nen titel</h2>
      <Age nr={5} />
      <Age nr={6} />
      <Age nr={7} />
      <Message txt="dit is iets zot" />
      <Message txt="doe is normaal" />
      <Message txt="O" />
      <Message txt="M" />
      <Message txt="G" />
      <Message txt="They killed Kenny!" />
      <Name />
    </>
  );
}
```

zie mapje messages.jsx hoe je meerdere compnenten van een ander component kan laden hieronder een voorbeeld
belangrijk dat je het component importeert
```jsx
import Message from "./Message";

const Messages = () => {
  return (
    <>
      <Message txt="dit is iets zot" />
      <Message txt="doe is normaal" />
      <Message txt="O" />
      <Message txt="M" />
      <Message txt="G" />
      <Message txt="They killed Kenny!" />
    </>
  );
};
export default Messages;
```
