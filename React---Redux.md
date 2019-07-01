### Redux
Redux is a library for React that improves state management for larger applications with many components.  It uses actions and reducers to interact with a global store that holds the state for the entire application.  In larger apps, state management gets more and more complex as individual local states expand and get shared to lower components through props.  Redux builds a baseline complexity that doesn't increase with the size of the application. 

#### Store
The store is a single application state that gets shared with other components.  It is not interacted with directly from other components or even itself.  A reducer is  used to interact with Redux state.

#### Reducers
Reducers hold the functionality for interacting with the store.  Determining which action is called and what the data is come from the action that is called.  Most often a reducer will make use of switch cases to determine which function to run.

#### Actions
Actions are what the actual components will call in order to interact with the state in the store.  An action is composed of a type and a payload.  The type is a string that the reducer reads to determine the function to perform, and the payload is any data that the component want to send to state.  There is no specific data type required for the payload; it can be anything.