# Setup

`npx create-react-app ./` will create the app in the current directory.

Adding typescript to CRA afterward will not automatically add a tsconfig.json file and you will have to manually add one.

`react-router-dom` has changed considerably. Do not wrap the `<App/>` in _index.tsx_ with `<BrowserRouter/>`. Instead, place the `<BrowserRouter/>` at the top level of _App.tsx_ surrounding everything.

# Component Lifecycle

![React Component Lifecycle](https://media.geeksforgeeks.org/wp-content/uploads/lifecycle_reactjs.jpg)

Render and re-render happen every time the state of a component changes. Not only does the component with the state re-render, but all of the child components re-render. This poses some performance issues unless we optimize.

Optimization Methods:

1. useMemo to wrap components
2. Add key to elements that are in a map
3. Separate the state and the element into its own component with no child components.

Resources: https://www.geeksforgeeks.org/reactjs-lifecycle-components/ & https://felixgerschau.com/react-rerender-components/ & https://blog.isquaredsoftware.com/2020/05/blogged-answers-a-mostly-complete-guide-to-react-rendering-behavior/

# useEffect

`useEffect(() => {})` runs on mount and every update

`useEffect(() => {}, [])` runs only on mount

```
useEffect(() => {    ///runs on mount and on unmount
   console.log("The component has mounted");
   return() => {
      console.log("The component has unmounted");
   };
}, []);
```
`useEffect(() => {}, [stateVar]);` runs on mount and update

```
useEffect(() => {   //cleanup(unmount) with dependency
   console.log(`update count ${count}`);
   return () => {
      console.log(`cleanup count ${count}`);
   };
}, [count]);
```
This example will run like so...
* mount
* update count 0
* cleanup count 0
* event that changes state variable count
* update count 1
* cleanup count 1

Resource: https://www.youtube.com/watch?v=3Wb9l18KoxI

# Javascript Callback

_callback function_: a function passed into another function as an argument, which is invoked inside the outer function to complete some kind of routine or action

_high-order function_: a function that accepts a function as an argument

`function highOrder(var, callback)`

_anonymous callback_

`function filter(numbers, function(number){});`

_arrow callback_

`function filter(numbers, (number) => number % 2);`

_synchronous callback_: execute at the same time as the high-order function

_asynchronous callback_: executes after the high-order function; a callback to continue code execution after an asynchronous operation; instead of nesting callbacks use async/await or .then() promises

Resource: https://www.javascripttutorial.net/javascript-callback/

**Callback Queue**

Anytime there is a callback it gets popped off the call stack into the callback queue. When the call stack has finished and is empty the Javascript Event loop places functions from the callback queue into the call stack. It's like they're set aside in a waiting room until they can be served with no one else in the restaurant.

Resource: https://www.javascripttutorial.net/javascript-event-loop/

# useCallback

_useCallback_ returns the memoized version of a callback function which only changes if the dependency changes

Every re-render of a component will re-create its functions unless they are wrapped in useCallback. With useCallback, it will only re-create the function if the dependencies change.

In this example changeCount and changeOtherCount will be re-created on every render. That means if you changed count then both functions will be re-created.

```
const [count, setCount] = useState(0);
const [otherCount, setOtherCount] = useState(0);

const changeCount = () => {
  setCount(count + 1);
};

const changeOtherCount = () => {
  setOtherCount(otherCount + 1);
};

```

In this example with _useCallback_, changeCount will only be re-created if count changes and changeOtherCount will only be re-created if otherCount changes. It isolates the functions so that changeCount cannot effect changeOtherCount.

Good Use Case #1: it involves internalized state

```
const [count, setCount] = useState(0);
const [otherCount, setOtherCount] = useState(0);

const changeCount = useCallback(() => {
  setCount(count + 1);
}, [count]);

const changeOtherCount = useCallback(() => {
  setOtherCount(otherCount + 1);
}, [otherCount]);

```

Good Use Case #2: useEffect with useCallback

```
const [count, setCount] = useState(0);

const myCallback = useCallback(() => {
   console.log(count);
},[count]);      //if count has not changed then myCallback does not run; thus preventing endless useEffect calls

useEffect(() => {
  myCallback();         //calls myCallback
}, [myCallback]);       
```

Good Use Case #3: when rendering a memoized component that contains a large list of items

Bad Use Cases:
Wrapping every click handler and small callback into a useCallback hook increases the complexity of the code. While it may not create a new instance of the callback, it still has to render the useCallback hook and memoize its contents. The cost of re-creating small callbacks does not exceed the cost of hooks and memoization.

**Discussion with a Lead Dev about useCallback:**

"In the past, I’ve usually added them in an as-needed situation as I see things rendering way more than they need to. Classic example is a list view of some sort that has a bunch of children, but maybe a button that does the same thing for all of them. Skipping that re-render for a long list is a big benefit."

Should every function that is being passed through props to a child component be wrapped in useCallback because new instances should affect the child component?

"If a parent component had its own state that didn’t affect the children and it was passing a function down, it would still render all the children when the parent state changes (‘cause the function definition is different on that render). But if you wrap the useCallback around that function, the parent state can change and it’ll pass a stable function down to the children and skip the render if you memo that child."

Resources: https://reactjs.org/docs/hooks-reference.html#usecallback & https://www.youtube.com/watch?v=V82kM9otV-M & https://dmitripavlutin.com/react-usecallback/

# Debouncing and Throttling Events

These are useful for scroll events, resizing events, typing in filter inputs, and making multiple API requests.

_debounce_: Grouping a sudden burst of events (like keystrokes) into a single one.

_throttle_: Guaranteeing a constant flow of executions every X milliseconds. Like checking every 200ms your scroll position to trigger a CSS animation.

<img width="715" alt="Screen Shot 2023-01-06 at 1 41 12 PM" src="https://user-images.githubusercontent.com/42557377/211077605-da6099e3-43c5-4765-8260-b21e8154fa9f.png">

Do not forget to do a cleanup with useEffect when dealing with debounce and throttle so that the function does not trigger after it has unmounted.

useMemo is preferred because it stores the dependencies as well as the memoized function. useCallback may throw some ESlint errors about exhaustive dependencies.

Resources: https://css-tricks.com/debouncing-throttling-explained-examples/ & https://dmitripavlutin.com/react-throttle-debounce/#2-debouncing-a-callback-the-first-attempt & https://kyleshevlin.com/debounce-and-throttle-callbacks-with-react-hooks



