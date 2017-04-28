The front end to ToastDos uses a few technologies that contributors should be familiar with.

A lot of these patterns and practices may be new and mysterious to developers who haven't used them or similar ones before. The documentation should definitely be looked at to get a grasp of the core concepts from each of these libraries.

### ReactJS https://facebook.github.io/react/

React is a Javascript UI library. It organizes the UI elements into modular **components**. Components can have properties passed in which determine how it renders and its behavior.

### Redux http://redux.js.org

Redux is a state container for JavaScript web applications. Redux manages a global state for your application, thats state is updated via dispatching predefined **actions**. **Reducers** then handle these actions and based on the type of action and data from the action, update the state accordingly. React components can have some of their properties mapped to parts of the redux state, when those parts of the state change the components will automatically update to reflect those changes.

### React-Redux https://github.com/reactjs/react-redux

Provides some simple but useful utilities for connecting react components to your redux state (as mentioned above).

Using React and Redux together like this is a very common practice in modern web applications, so searching for resources on using them should not be difficult.

### Reselect https://github.com/reactjs/reselect

Reselect provides some useful utilities for building state **selectors**. We mentioned above that its common to connect properties of your react components to pieces of your state. Selectors provide a helpful layer of abstraction for doing that as your application and redux state grow in size. Selectors let you define more complex logic for pulling computed properties out of your state.

It's good practice to avoid data redundancy in your redux state for consistency, so if something can be computed from 2 or more pieces of your state, or from performing some computations on parts of the state, then that property should not be stored in the state, it should instead be computed when needed.

For example, the JSON web token (JWT) that our application uses for authentication is stored in the redux state, the token itself contains information such as the user id it represents and when the token expires, but the token must be decoded to get this. We write a selector that decodes the token to get its data, and another selector that pulls the expiration time from that decoded JWT data. When we want to know the expiration we call the expiration time selector.

What's the advantage to this? Well it offers us a few things.

Selectors are "composable", which means that we can "compose" a complex selector from other simpler selectors. Reselect provides a mechanism for this via the `createSelector` function. So for our expiration selectors, it would compose off of the jwtDecode selector and from that pull out the expiration property. Reselect selectors made with createSelector are smart though, they will only recompute values if and of their base simple selectors values have changed, which means then when we access this computed value we don't need to recompute it every time, but reselect will automatically do it when needed.

* Redux State (contains the raw, encoded JWT, along with all other application state) =>
* jwtSelector (Selects the JWT from the state) =>
* jwtDataSelector (Decodes the JWT which was selected by the jwtSelector, we now have the JWT data, which is now just JSON)
* jwtExpirationSelector (Pulls specifically the expiration property from the decoded JWT data object)

Now whenever we want to get the JWT expiration data, we can just use the jwtExpirationSelector, even tho are state still only contains the raw, encoded JWT.


The other major advantage of this is that it lets us put this logic in one place. Multiple components may use the same piece of the state of course, but other parts of the code may use it as well. For example some of the the action creators use pieces of the state.



