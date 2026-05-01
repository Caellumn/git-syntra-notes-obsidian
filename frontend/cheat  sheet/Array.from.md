Array.from maakt van een element een array
Array.from heeft 2 argumenten
in het eerste geven we de lengte dat hij mag geven( we kunnen andere dingen geven dan enkel lengte bv zet hier een variabele en dan zal hij de variabelen in een array veranderen, het tweede is een placeholder om de index aan te geven ook al gebruiken we die niet moet je die meegeven als je hier een functie op wilt oefenen
op deze manier moet je geen push gebruiken en kan je daarna joinen 
dus in short
we maken een lege array van een lengte van 10 en dan hebben we een maaltafel ingevuld op elke index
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

Array.from({ length: 10 }, i => number * (i + 1)) // This will cause an error
```