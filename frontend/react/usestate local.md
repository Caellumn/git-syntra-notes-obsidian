#react #usestate
usestate local werkt in de componnt file

een vb is 
in een Multiplication component
voor een element per lijst in een array te zetten maak je een element in de .map/filter/reduce
en dan in het element zet je de functie verder in waardoor er per "el" een extra html element gemaakt wordt
bij de functie zoals hier op lijn is het standaard props.list
wij destructeren waardoor er in dit geval {list} staat na de } definieer je het type in dit geval was het een object met daarin een array van nummers
als het een type is maken we een type aan in een aparte folder types.ts LET OP "TS" niet tsx alle types mogen in dezelfde file [[types]]
```TSX
const Multiplication = ({ list }: { list: number[] }) => {
  return (
    <div>
      {list.map((el: number) => (
        <div key={el}>
          - {Array.from({ length: 10 }, (_, i) => el * (i + 1)).join(",")}
        </div>
      ))}
    </div>
  );
};
export default Multiplication;
```