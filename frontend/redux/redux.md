#redux 

importeer 
``` js
<script
      src="https://cdnjs.cloudflare.com/ajax/libs/redux/4.2.1/redux.js"
      integrity="sha512-Olr8rkMYuxq3KpAPjYA/mAVYe7EIEP4RkhoAvD/qOrlauzE4CTvpQSg/cRX0/5Qreret4aobD0vg1xtjBqR7VA=="
      crossorigin="anonymous"
      referrerpolicy="no-referrer"
    ></script>
```

## reducer
een reducer heeft 2 parameters een state die zetten we gelijk aan een initielewaarde en een actie
```js 
<body>
    <script>
      //INITIAL STATE
      const initialState = {
        counter: 6,
      };
      //reducer verwacht 2 zaken state en action
      const reducer = (state = initialState, action) => {
        switch (action.type) {
        //zo geef je door wat hij moet doen
          case "INCREMENT":
            return {
              ...state,
              counter: state.counter + 1,
            };

          case "DECREMENT":
            return {
              ...state,
              counter: state.counter - 1,
            };
          default: {
            return state;
          }
        }
      };

      console.log(Redux);
      const store = Redux.createStore(reducer);
      // wachten dat alle html is ingeladen
      document.addEventListener("DOMContentLoaded", (event) => {
        console.log(document.getElementById("counter"));
        //     console.log(store.getState());
        //     store.dispatch({ type: "INCREMENT" });
        //     store.dispatch({ type: "INCREMENT" });
        //     store.dispatch({ type: "DECREMENT" });
        //   console.log(store.getState());
        
        function renderCounter() {
          document.getElementById("counter").innerText =
            store.getState().counter;
        }
        renderCounter();
        store.subscribe(renderCounter);
        document.querySelector("#btn_min").onclick = () => {
          store.dispatch({ type: "DECREMENT" });
        };

        document.querySelector("#btn_plus").onclick = () => {
          store.dispatch({ type: "INCREMENT" });
        };
      });
    </script>

    <h1 id="counter">6</h1>
    <button id="btn_min">-</button>
    <button id="btn_plus">+</button>
  </body>
```

## stap2
```js
<body>

    <script>

      //ACTIONS TYPES

      const INCREMENT = "INCREMENT";

      const DECREMENT = "DECREMENT";

      const SETVALUE = "SETVALUE";

  

      //INITIAL STATE

      const initialState = {

        counter: 6,

      };

      const reducer = (state = initialState, action) => {

        switch (action.type) {

          case INCREMENT:

            return {

              ...state,

              counter: state.counter + 1,

            };

          case DECREMENT:

            return {

              ...state,

              counter: state.counter - 1,

            };

          case SETVALUE:

            return {

              ...state,

              counter: action.payload,

            };

          default: {

            return state;

          }

        }

      };

  

      console.log(Redux);

      const store = Redux.createStore(reducer);

      // wachten dat alle html is ingeladen

      document.addEventListener("DOMContentLoaded", (event) => {

        console.log(document.getElementById("counter"));

  

        function renderCounter() {

          document.getElementById("counter").innerText =

            store.getState().counter;

          const val = store.getState().counter;

          document.getElementById("input").value = val;

          document.getElementById("counter").innerText = val;

        }

        renderCounter();

        store.subscribe(renderCounter);

        document.querySelector("#btn_min").onclick = () => {

          store.dispatch({ type: DECREMENT });

        };

  

        document.querySelector("#btn_plus").onclick = () => {

          store.dispatch({ type: INCREMENT });

        };

  

        document.querySelector("#input").addEventListener("input", (e) => {

          store.dispatch({ type: SETVALUE, payload: e.target.value });

        });

      });

    </script>

  

    <h1 id="counter"></h1>

    <button id="btn_min">-</button>

    <button id="btn_plus">+</button>

    <input type="number" id="input" />

  </body>
```