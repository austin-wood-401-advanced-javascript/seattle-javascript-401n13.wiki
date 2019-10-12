## CombinedReducers()
* takes in an object as an argument
* The object properties are what we will point to to access the reducer functions.
* The values on the object will be the reducer functions matched with their named reducer property.

### Reducers
* Should be a switch statement 
* Each case should handle a piece of state when called
### Redux Middleware

* When passing in middleware with applymiddleware it follows this syntax ``` applyMiddleware ({ getState, dispatch }) => next => action ```
Middleware for react seems pretty limited, or maybe I just don’t see the reason for it beyond Thunk
####  applyMiddleware takes in the list of middlewares to run. ****