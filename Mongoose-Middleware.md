Mongoose middleware (also called hooks) are defined inside of the schema for a collection.  They are set to trigger on specific method calls to the model, and can fire off either before or after the method is called.  To use middleware before the method, pre hooks are used.  Post hooks happen after the method and any pre hook middleware.  Both types of hooks share a similar syntax.

Hooks can be called either synchronously or asynchronously.  They make use of the next method for synchronous operation, and can either return a Promise or make use of async/await for asynchronous operation.  If the hook gets called or not depends on the method that is called in the model.

#### Examples:
##### Synchronous pre hook on .save()
```
categories.pre('save', (next) => {
  // do something before the .save() method fires.  Call next() when done.
  next();
}
```
##### Asynchronous pre hook on .find() with a Promise
```
products.pre('find', () => {
  // do some work, then return a promise object
  return new Promise((resolve, reject) => {
    // handle resolve and reject here
  });
}
```
##### Asynchronous post hook on .save() with async/await
```
categories.post('save', async () => {
  // await some asynchronous work, return the result
  let result = await someAsyncThing();
  return result;
}
```

There are many models and queries that can have pre and post hooks applied.  Here are some of the more common ones:
```
'validate'
'save'
'remove'
'init' (this fires when the collection is initialized and is always synchronous)
'find'
'findOneAndUpdate'
'findOneAndDelete'
```
