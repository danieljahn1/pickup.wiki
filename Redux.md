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
* events (array holding objects). Stores the details of the events.
* organizers (array holding objects). Stores the association between users and the events the user created.
* participants (array holding objects). Stores the association between users and the events the user signed up to join. 
* loadedEventsJsonFile. Flags whether or not the data from the external JSON files have been loaded. 
* eventLastViewed (array). Stores the details of the event the anonymous user was viewing. This allows the page to redirect to the last viewed event once they either log in or sign up.

#### Root Reducer
* Each if statement calls its respective action in order to update the state.

Example:
```     
if (action.type == "EVENT_CREATE") {
        state = {
            ...state,
            events: action.payload,
        }
    } 
```