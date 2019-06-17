React uses a concept called components to build individual parts of a UI that contain both the rendering logic, and the logic used to build the data that is to be displayed.  React makes great use of a syntax extension library called JSX to help achieve this.  JSX takes the form of tags that look like HTML elements, but can be injected with JavaScript expresions to control what information is displayed.  This is done by wrapping the expression in curly braces inside JSX element tags.

These would render the same:

`<h1>I am a JSX element</h1>`

```
const text = 'JSX element';
<h1>I am a {text}</h1>
```

Elements and components are rendered to the DOM by calling the `ReactDOM.render` function with the element/component to render, and an element that exists on the actual HTML page where the rendering will take place.  Typically, the is a <div> with the id of "root"

In React, a component is a collection of logic, expressions, and JSX tags that together form a single piece of the UI with all of it's logic and rendering contained within itself.  Components can also contain other child components.  Structuring them in this way allows there to be one single `App` component with all the reat of the components for the page nested inside of it.
