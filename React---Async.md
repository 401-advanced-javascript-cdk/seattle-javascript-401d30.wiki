So far, all actions and reducers have been syncronous operations.  If we wanted to perform something asyncronously, such as an API call, we'll need to do something a bit differently.  

The most basic way is to have multiple actions that trigger at different points of an async function.  One can be fired when it starts, and another fires when it resolves.  In order to handle errors, a third can be used specifically for that purpose.

Another way is with the use of thunk middleware.  This middleware allows actions to be used as functions, rather than objects.  Actions used with thunk middleware can also dispatch other actiobs, creating a chain that triggers at different points during an asyncronous call.  