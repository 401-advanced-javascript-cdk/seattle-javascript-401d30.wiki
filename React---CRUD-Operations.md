With an understanding of how asynchronous actions are implemented in redux with thunk, standard CRUD operations can now be performed to read or make changes to a database.  Each type of operation will consist of two separate actions.  An action that is a function is passed to thunk, which calls the function with its arguments.  This sends the request to the API and any data it needs to successfully complete the request.  One a response is received, a synchronous action (as an object rather than a function) is passed to the next middleware in the chain or to the store's reducers.  This action will include the response as the payload, which the reducer then uses to update the state of the store.

#### Example

A post action is mapped to dispatch in a component:
```
const mapDispatchToProps => dispatch => {
  sendData: (postData) => dispatch(actions.sendPostData(postData));
}
```

An action is called to post data to a database:
```
let postData = { content: "I'm a POST request!" }
<button onClick = {() => this.props.sendPost(postData)> POST </button>
```

The action passes through thunk middleware.  It sees that it's a function, so thunk calls the action with the store reducer.

```
actions.js

export const sendPostData = postData => store => {
  return superagent.post(API_URL)
    .send(postData)
    .then(response => {
      return store.dispatch(sendResults(response))
    })
    .catch(console.error)
}
```
The above action will perform the API request with the postData, and upon recieving a response will call dispatch with a new synchronous action.  That action can be used to save the results to the store, or update the UI with success/failure confirmation.
