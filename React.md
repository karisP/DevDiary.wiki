A page about all things React.

`npx create-react-app ./` will create the app in the current directory.

Adding typescript to CRA afterward will not automatically add a tsconfig.json file and you will have to manually add one.

`react-router-dom` has changed considerably. Do not wrap the `<App/>` in _index.tsx_ with `<BrowserRouter/>`. Instead, place the `<BrowserRouter/>` at the top level of _App.tsx_ surrounding everything.

# Component Lifecycle

![React Component Lifecycle](https://media.geeksforgeeks.org/wp-content/uploads/lifecycle_reactjs.jpg)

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

# useCallback

_callback function_: a function passed into another function as an argument, which is invoked inside the outer function to complete some kind of routine or action

_high-order function_: a function that accepts a function as an argument

`function highOrder(var, callback)`

_anonymous callback_

`function filter(numbers, function(number){});`

_arrow callback_

`function filter(numbers, (number) => number % 2);`

_synchronous callback_: execute at the same time as the high-order function

_asynchronous callback_: executes after the high-order function; a callback to continue code execution after an asynchronous operation; instead of nesting callbacks use async/await or .then() promises

