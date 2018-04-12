## User Profile
The user profile page displays the user's details along with the events they either created or joined.


#### User Profile Details
The events are loaded from the seed data stored in Redux. The loggedInUser property contains the user's details and is mapped to render on the page.
```
const mapStateToProps = state => {
    return {
        loggedInUser: state.loggedInUser,
        events: state.events,
        participants: state.participants,
        organizers: state.organizers

    }
}
```

#### Events
The getGames function displays the events which the user created or joined. It takes in an parameter of "Participant" or "Organizer", which then filters the appropriate property from Redux. If no events were created or joined, then an appropriate message is displayed.
```
if (eventType == "Participant") {
            // Get the events from the participants array
            signedUpEvents = this.props.participants.filter( item => item.userId == this.props.loggedInUser[0].id );
        }
        else {
            // Get the events from the organizers array
            signedUpEvents = this.props.organizers.filter( item => item.userId == this.props.loggedInUser[0].id );
        }


 // Get the events and display them
        // Loop through the participants or organizers filtered array. 
        // If eventID is found in events, then store into the temp array and display the events
        var displayEvents = [];
        for (var i = 0; i < signedUpEvents.length; i++) {
            // Filter the events from redux based on the eventID
            var eventsCopy = this.props.events.filter( item => item.id == signedUpEvents[i].eventID);
            displayEvents.push(eventsCopy[0]);
        }

        // Display the events from the temp array
        return displayEvents.map( (item, index) =>  
            <div key={ index }>
                <Link to={'/eventdetails/' + item.id}>
                <div className="user-profile-signedup list-group col-md-12">
                    <div className="col-md-2 user-profile-align">{ this.formatDate(item.date) }</div>
                    <div className="col-md-3">&nbsp;{item.category}</div>
                    <div className="col-md-7"> { item.event }.  { item.venue}</div>                
                </div>
                </Link>
            </div>

```
