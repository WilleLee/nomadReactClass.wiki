## JSX

JSX: Extended use of JavaScript. Quite similar to the normal HTML.

`const Title = () => ( <h3 id="title" onMouseEnter={() => console.log("mouse entered!")}>Hello, I'm a title!</h3> );`

`const Button = () => ( <button>Click me!</button> );`

`const Container = () => ( <div><Title /><Button /></div> );`

But browsers don't understand JSX, so it is required to use Babel to transform JSX codes into normal JavaScript.

## State

WHERE THE DATA WILL BE IN!

React.js changes the thing that has been changed only.

And we are too lazy to re-render(explicitly) every time that a component is changed.

### how to trigger rendering automatically, where to put data

(inside of the function App)

`const data = React.useState()`

`console.log(data)`

// [undefined, _f_] = [the data put, function to change the data]

(Such code can be assigned like below as well.)

`const [counter, setCounter] = React.useState(0)`

The default value of 'counter' will be 0, and 'setCounter' will be the function to modify the value of 'counter', as the modifier function assigned in React.useState of React.js implicitly re-renders the app at the same time, so that the app is able to show the current value immediately.

`const onClick = () => { setCounter(counter + 1) };`

There are two ways to change the value of the current state.

The first one is to **put** the new value directly into the modifier function.

The second one is to **calculate** a new value using the previous value of the state.

`setCounter((currentValue) => currentValue + 1)`

(modifier functions receive the current value of states as their first argument)

USE FUNCTION BASED ON THE CURRENT VALUE!

## Props

We don't know yet how to reuse react component.

`function Btn( props ){ console.log(props); return ( <button style={{/*...*/}}>{props.text}</button> ); }`

`// console shows an object, which is a props called`

`function App(){ return ( <Btn text="save" /> <Btn text="confirm" /> ); }`

Using components with props allows developers to reuse the same components that include needed elements such as its style multiple times.

As the App function above shows, it is possible to send whichever properties to the object called 'props' that is used as the only argument for the component function.

Since the props object consists of properties sent from App function, it is possible to describe this like below.

`function Btn( {text} ){ console.log(props); return ( <button style={{/*...*/}}>{text}</button> ); }`

ALTHOUGH one specific element other than others cloning the same component is reassigned, all the elements related are being re-rendered!

At this point, it is useful to MEMORIZE the once-created features of the component, thus the browser won't re-render those unnecessarily unless it is changed.

Here we can use MEMO imported from "react".

`import { memo, useState } from "react";`

`function Btn({text, changeValue}){ return ( <button onClick={changeValue} style={{/*...*/}}>{text}</button> ); }`

`// if props don't change, a component doesn't need to be re-rendered!`

`const MemorizedBtn = memo(Btn); // memorized versions of Btn`

`function App(){ const [value, setValue] = useState("save changes"); const changeValue = () => setValue("revert changes"); return ( <div className="App"> <div><MemorizedBtn text={value} changeValue={changeValue} /><MemorizedBtn text="continue" /></div> </div> ); }`