ACL is implemented in React by creating a component that uses app state to verify credentials and return tokens from an API.  The response will include the user's role, and any capabilities they're permitted to perform.  The capabilities may be encoded into the token, but care must be made to avoid revealing the user's information or any environment secrets when decoding the token, as it will be exposed in the front end.

Capabilities are enforced by wrapping other components or elements with an <Auth /> component that carries the capability needed as a prop.  When the component that contains an <Auth /> component is mounted and rendered, anything inside the <Auth /> component will not be displayed unless the user is signed in.  If the <Auth /> component also has a capability prop, the user must also have that capability to view it.

An If component is used to control what is visible to a user before and after they are logged in.  Once a user logs in, a value in state (or context) will trigger the condition that's being checked.

```
// this.context.userLoggedIn = false;
<If condition={!this.context.userLoggedIn}> // if not signed in, all a user sees is the Signup and Login components.
  <Signup />
  <Login />
</If>
<If condition={this.context.userLoggedIn}> // Once logged in, userLoggedIn variable is changed to true, hiding the above components and showing the rest.
  <Auth>
    <p>Welcome, user</p>  // This is visible to anybody logged in.
  </Auth>
  <Auth capability='admin'>
    <p>Welcome, admin</p> // This is also visible to a user with the 'admin' capability
  </Auth>
</If>
```