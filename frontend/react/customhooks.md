
This could be useful for sending an analytics event (for example, using Google Analytics).  
Assuming that you have Google Analytics setup in your project, you can create your own custom hook that sends an event when a component renders, for example:

```javascript
import {useEffect} from "react";

function useAnalyticsEvent() {
    useEffect(() => {
        gtag("event", "component_rendered");
        //console.log("blabla") voor iets te loggen
    }, []);
}
```

The `gtag` function is provided by the Google Analytics library (assuming you have it included in this project). The point of this example is to show you that you can send the analytics event only once after the component has rendered the first time. That's because we're using `useEffect(..., [])`.
You can do so much more with custom hooks, such as receiving parameters, returning items, calling `useState`, etc.

## # Moving hooks into their own file
To make things cleaner, name the file that contains a custom hook: `[useSomething].js`, replacing the `[useSomething]` with the name of your hook.

```javascript
// useHelloWorld.js
import {useEffect} from "react";

export default function useHelloWorld() {
    useEffect(() => {
        console.log("Hello World!");
    });
}
```

### Chapter Recap

- Building your own hooks allows you to:
- 1. easily reuse code in several components, which makes it easier to share common functionality.
- 2. build abstractions that make some complicated logic easier to read.
- A custom hook is a JavaScript function whose name starts with **use**.
- A custom hook is able to call other hooks (for example, `useEffect`, `useState`, etc.).
- Your custom hook can call `useEffect` as long as `useEffect` is imported.
- Everything you know from `useEffect` still applies (for example, dependencies array).
- The recommendation of this course is to name your hooks `[useSomething].js`, replacing the `[useSomething]` with the name of your hook.
- Don't forget to import `useEffect` (or other React hooks) that you're using in the file where you define your custom hook.
- You need to `export default` your custom hook so that you can import it in other files.


