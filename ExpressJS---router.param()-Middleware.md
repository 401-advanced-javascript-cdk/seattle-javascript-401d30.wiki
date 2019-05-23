The `router.param()` method is used in order to use parameters inside of a router module in Express.  This method takes two parameters: a parameter value and a callback.
Let's say we had a router module with the following route: 
```
router.get('/categories/:id', function (req, res) {
  // do some work
  res.status(200).send(req.body);
});
```
We can't use the parameter through `req.params.id`.  Rather, in order to access the parameter `id`, we would use `route.param()` to access it:
```
router.param('id', (req, res, next, id) => {
  // access to 'id' is now available in here
  // call next at the end to continue through the middleware chain when done
  next();
}
```
`router.param()` takes in the parameter string from the route and a callback function with the shape of request object, response object, then the parameter that's being passed through.

When parameters are passed this way, it's important to remember that it doesn't make it available to all routes.  It will only be exposed to the routes inside of the router module it's defined in.  It also only triggers once per middleware chain event, even if there are multiple defined routes with the same endpoint and parameter definition.