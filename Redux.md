## Actions
Actions are stored in actions.js within the src/redux directory.

Example action:
``` export const eventCreate = newEvent => ({type: 'EVENT_CREATE', payload: newEvent}) ```


## Reducers
Reducers are stored in reducers.js within the src/redux directory.

#### Initial State
Initial state contains the initial data used to test out the site to make sure the data loads.

The initial state contains the following properties:
* loggedInUser (array). Stores the details of the user who logs in to the site.
* usersArr (array holding objects). Stores the details of the user accounts. 