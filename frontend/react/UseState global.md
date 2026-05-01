#react #usestate
usestate global is usestate gebruiken in de app.tsx
Dit maakt eigenlijk op de content we laten zien

```TSX
const [friends, setFriends] = useState<Friend[]>([
    { id: 1, name: "bob" },
    { id: 2, name: "bobby" },
  ]);
  const removeFriend: RemoveFriend = (id) =>
    setFriends(friends.filter((f) => f.id !== id));
  return (
    <>
      <Math a={5} b={9} />
      <Math a={3046454515615665165156} b={1651643561654616545616684065198498} />
      <hr />
      <hr />
      <Message kleur="red" text="this is a message" />
      <Message kleur="rebeccapurple" text="this took way to long" />
      <hr />
      <hr />
      <Ball />
      <hr />
      <hr />
      <Multiplication list={[2, 7, 6]} />
      <hr />
      <hr />
      <DitchFriends list={friends} removeFriend={removeFriend} />
    </>
  );
```

