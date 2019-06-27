Context is a feature buikt into React that allows data to be passed down to it's children wirhout useing props.  One of its main advantages over props is that it doesn't need to be passed down child-to-child.  Any children of a context provider can access the context, regardless of how deep it is.

Context is created by defining a class to contain the structure of the context data.  This is done by creating a standard React component with state.  This class then renders an actual Context class by defining a variable as the `React.createContext` method (`const Context = React.createContext();`) and rendering the Provider with the class's state as the value prop.

```
const Context = React.createContext(); 
class ContextProvider ... {

...

render() {
  return(
    <Context.Provider value={this.state} />
      {this.props.children}
    </Context.Provider>
  );
}
```

Both the ContextProvider class and the Context created from `React.createContext` need to be exported.  The provider is used to link the context to its children, and Context is used in the children to access the data from `this.context`.