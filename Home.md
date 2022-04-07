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

