#react #redux #reducers #slices

vite opstarten met
npm create vite@latest . -- --template react-ts
npm i redux react-redux
npm install redux react-redux
npm install @types/react-redux
npm install redux-logger @types/redux-logger (optional for logging)
npm i @reduxjs/toolkit

## project form
==src/==
  ==├── store/==
  ==│    ├── index.ts         # Store configuration== 
  ==│    └── todosSlice.ts    # Todo-related state, actions, reducer==
  ==└── components/==
       ==└── Todos.tsx        # Todo component==

## typeren/definieren in de slices 

### voorbeeld met todosSlice.ts

maak slicers in de store zoals de todoSlice hierboven
typeer ze wat je nodig hebt
in dit geval typeren we een SINGLE TODO
en de todostate is getypeerd als een array van single todo's

we typeren ook de initial state meestal zal de inittial state enkel {} zijn en vul je als het project aan

```tsx
import { nanoid } from "nanoid"; 
//Define the Todo item structure 
type Todo = { 
	id: string; 
	text: string; 
	done: boolean; 
}; 
// Define the shape of the entire Todo state 
export type TodoState = { 
	todos: Todo[]; 
}; 
// Initial state with some sample todos 
const initialState: TodoState = { 
	todos: [ { id: nanoid(), 
	text: "Learn React", 
	done: true, }, 
{ 
	id: nanoid(), 
	text: "Learn Redux", 
	done: false, 
	} 
  ], 
};
```

nog steeds in todosSlice.ts

definieer de actiontypes en creators
dit zijn eigenlijk de namen van de functies 
deze namen gebruiken we om reducers aan te maken

```tsx
// ACTION TYPES - strings that identify the actions
const ADD_TODO = "ADD_TODO";
const TOGGLE_TODO = "TOGGLE_TODO";
const DELETE_TODO = "DELETE_TODO";

// ACTION CREATORS - functions that return action objects
export const addTodo = (text: string) => ({ 
  type: ADD_TODO, 
  payload: text 
});

export const toggleTodo = (id: string) => ({ 
  type: TOGGLE_TODO, 
  payload: id 
});

export const deleteTodo = (id: string) => ({ 
  type: DELETE_TODO, 
  payload: id 
});
```

daarna maken we de reducers in de slice
een reducers heeft een state en een action
en een action heeft SOMS een payload 
en defnieren we de SELECTORS ==**let op**== Rootstate hebben we nog niet gemaakt die gaan we maken in de indext.ts!!!! index.ts kan ook store.ts 

```tsx
// REDUCER with proper return type
const todosReducer = (
  state: TodoState = initialState,
  action: TodoAction | UnknownAction
): TodoState => {
  if (action.type === ADD_TODO && typeof action.payload === 'string') {
    return {
      ...state,
      todos: [
        ...state.todos,
        { id: nanoid(), text: action.payload, done: false },
      ],
    };
  }
  
  if (action.type === TOGGLE_TODO && typeof action.payload === 'string') {
    return {
      ...state,
      todos: state.todos.map((todo) =>
        todo.id === action.payload ? { ...todo, done: !todo.done } : todo
      ),
    };
  }
  
  if (action.type === DELETE_TODO && typeof action.payload === 'string') {
    return {
      ...state,
      todos: state.todos.filter((todo) => todo.id !== action.payload),
    };
  }
  return state;
};

// SELECTORS
// This selector function retrieves the todos array from the Redux store
// It takes the entire store state (RootState) as an argument
// and returns the todos array from the todosSlice
export const getTodos = (storeState: RootState) => storeState.todosSlice.todos;

export default todosReducer;
```

## index.ts (store.ts / todo.ts)
de index.ts is niet hetzelfde als de index.tsx!!!! (vite noemt dit bij ons main.tsx)
de indext.ts is de config van de reduxTodo (reduxstore hoe je het ook wilt noemen)

we typeren rootReducer met de slices op deze manier kunnen makkelijk typeren
en kunnen we op alle slicers nu het volgende importeren
```tsx
import { RootState } from ".";
```

```tsx
import { createStore, combineReducers, applyMiddleware } from "redux";
import counterReducer from "./counterSlice";
import logger from "redux-logger";
import todosReducer from "./todosSlice";
import themeReducer from "./themeSlice";

// Define the root reducer using combineReducers with explicit typing
const rootReducer = combineReducers({
  counterSlice: counterReducer,
  todosSlice: todosReducer,
  themeSlice: themeReducer,
});

// Define RootState type from the rootReducer
export type RootState = ReturnType<typeof rootReducer>;
// Create the Redux store with proper typing
const store = createStore(rootReducer, applyMiddleware(logger));
export default store;
```

## implementing redux in de app

ga naar de index.tsx / main.tsx
we gaan de provider rond de app wrappen

```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App.tsx";
import { Provider } from "react-redux";
import store from "./store";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <Provider store={store}>
      <App />
    </Provider>
  </StrictMode>
);
```


## components maken
nu alles opgezet is kunnen we components maken met de logica van react
voor onze todolist hebben we een todo.tsx nodig en todos.tsx
deze worden samen gemaakt dus er is geen manier om te zeggen eerst dit dan dat
we beginnen met de Todos.tsx!
let op waar we nu allemaal van importeren, de slices die we gemaakt hebben gaan we importeren of toch allesinds de reducers
dit gaat enkel om redux
in werkelijkheid zit er nog logica in qua useState handleOnSubmit etc

met "useSelector" kunnen we data halen van de store
met "dispatch" kunnen we acties dispatchen met redux
ook forms zijn makkelijker sinds react 19!!!! FormEvent en FormData maken het veel makkelijker

aangezien we useDispatch() naar naar dispatch hebben we hernoemt
kunnen we iets meegeven
daar geven we addTodo Mee wat terug iets verwacht 
daar geven we de formData mee 
```tsx
dispatch(addTodo(formData.get("text")as String));
```

```tsx
import Todo from "./Todo";
import styles from "../css/Todos.module.css";
import { useSelector, useDispatch } from "react-redux";
import { addTodo, getTodos } from "../store/todosSlice";
const Todos = () => {
  const todos = useSelector(getTodos);
  const dispatch = useDispatch();
  
  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    // FormData is a built-in Web API that creates an object
    // representing form field name/value pairs
    // e.currentTarget refers to the form element that triggered the event
    const formData = new FormData(e.currentTarget);
    dispatch(addTodo(formData.get("text") as string));
  };
  
  return (
    <div className={styles.todos}>
      <form action="" onSubmit={handleSubmit}>
        <input type="text" name="text" />
        <button>add</button>
      </form>
      <ul>
        {todos.map((todo) => (
          <Todo key={todo.id} todo={todo} />
        ))}
      </ul>
    </div>
  );
};

export default Todos;
```

onze todos zijn niks zonder een echte todo!
Normaal zeten we types in een aparte file maar voor snel gebruik staat het boven onze functie


```tsx
import styles from "../css/Todos.module.css";
import { deleteTodo, toggleTodo } from "../store/todosSlice";
import { useDispatch } from "react-redux";

//type Todo
type Proptypes = {
  todo: {
    id: string;
    text: string;
    done: boolean;
  };
};

const TodoList = ({ todo: { id, text, done } }: Proptypes) => {
  const dispatch = useDispatch();
  
  return (
    <li key={id} className={styles.todo}>
      <span className={done ? "done" : ""}>{text}</span>
      <button onClick={() => dispatch(toggleTodo(id))}>
        {done ? "✅" : "🟩"}
      </button>
      <button onClick={() => dispatch(deleteTodo(id))}>❌</button>
    </li>
  );
};

export default TodoList;
```

## App.tsx
importeer Todos en zet het in je App.tsx

```tsx
import Counter from "./components/Counter";
import Todos from "./components/Todos";
import ThemeSwitcher from "./components/ThemeSwitcher";
function App() {
  return (
    <>
      <h1>playing with redux in react</h1>
      <Counter />
      <hr />
      <Todos />
      <hr />
      <ThemeSwitcher />
    </>
  );
}

export default App;
```

#reduxtoolkit 
zo ziet de todoslice er dan uit met reduxtoolkit
```tsx
import { createSlice, PayloadAction } from "@reduxjs/toolkit";
import { nanoid } from "nanoid";

type Todo = {
  id: string;
  text: string;
  done: boolean;
};

export type TodoState = {
  todos: Todo[];
};

const initialState: TodoState = {
  todos: [
    {
      id: nanoid(),
      text: "Learn React",
      done: true,
    },
    {
      id: nanoid(),
      text: "Learn Redux Toolkit",
      done: false,
    }
  ],
};

const todosSlice = createSlice({
  name: "todos",
  initialState,
  reducers: {
    addTodo: {
      reducer: (state, action: PayloadAction<Todo>) => {
        state.todos.push(action.payload);
      },
      prepare: (text: string) => ({
        payload: {
          id: nanoid(),
          text,
          done: false,
        },
      }),
    },
    toggleTodo: (state, action: PayloadAction<string>) => {
      const todo = state.todos.find(todo => todo.id === action.payload);
      if (todo) {
        todo.done = !todo.done;
      }
    },
    deleteTodo: (state, action: PayloadAction<string>) => {
      state.todos = state.todos.filter(todo => todo.id !== action.payload);
    },
  },
});

export const { addTodo, toggleTodo, deleteTodo } = todosSlice.actions;
export default todosSlice.reducer;
```

en de configuration ( index.ts / store.ts) 

```tsx
import { configureStore } from "@reduxjs/toolkit";
import todosReducer from "./todosSlice";

const store = configureStore({
  reducer: {
    todos: todosReducer,
  },
  // Logger middleware is automatically added in development
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;

export default store;
```