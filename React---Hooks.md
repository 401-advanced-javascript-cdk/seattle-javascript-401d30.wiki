Hooks are a new feature of React that allows functional components to make use of React's state features.  It is an API of methods that mimic the functionality of state and side effect methods (componentDidMount, componentDidUpdate, etc.).  Hooks are not available in class components; they are for functional components only.

The primary method for accessing hooks is `useState`.  It uses JavaScript's array destructuring syntax to define a state variable and a method that operates on that state value.  Although `setState` operates just like a class component's state, it is different.  The value gets reset every time the component is re-rendered, whether the value changed or not.  It can also be any kind of variable, not just an object. This is then applied to the `setState` function with an initial state value passed into it:

`const [name, changeName] = setState('Chris');`

The function that is passed in can then be called with an operation to perform to change the state:

`<button onClick={ () => { changeName(name = 'Christopher') } }>Change Name</button>`

Hook can also be used to perform side effect methods on the functional component.  Side effect methods are methods that run whenever a component is mounted, updated, or unmounted.  In class components these are separated into different methods, while hooks have the `onEffect` method that operates as them all.  This is where you can define a function that will run every time the component is rendered.

```
const [name, changeName] = useState('Chris');
useEffect(() => {
  document.title = `${name}'s Functional Component`;
});

render() {
  return (
    <button onClick={ () => { changeName(name = 'Christopher') } }>Change Name</button>
    <div>{name}</div>
  );
}
```
The above would set 'Chris' as a `name` state variable, and when it first mounts will set the title to 'Chris's Functional Component'.  When the button is clicked, `name` will change to 'Christopher' and the onEffect function will run again, changing the title to 'Christopher's Functional Component'.