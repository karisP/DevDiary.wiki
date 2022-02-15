A page about all things React.

`npx create-react-app ./` will create the app in the current directory.

Adding typescript to CRA afterward will not automatically add a tsconfig.json file and you will have to manually add one.

`react-router-dom` has changed considerably. Do not wrap the `<App/>` in _index.tsx_ with `<BrowserRouter/>`. Instead, place the `<BrowserRouter/>` at the top level of _App.tsx_ surrounding everything.