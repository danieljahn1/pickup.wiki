## Event List
The event list page displays all events for a user to join.


#### List of Events
The events are loaded from the seed data stored in Redux.
```
const MapStateToProps = state => {
    return {
        events: state.events,

// Create a copy of the store's events array
        var eventsArr = this.props.events.slice();
```

#### Event Filtering
A drop down list on the page allows a user to filter the events based on the selected entry. The eventsArr is filtered then mapped in order to display the event categories the user selected.

```
if (this.state.filterBy != "" && this.state.filterBy != "All Events") {
     // Filter the array by the selected event category
     eventsArr = eventsArr.filter( (item) => item.category == this.state.filterBy  ); 
}
```

#### Event Status
The event's status (whether it is open for new participants along with the number of people playing) is displayed for each event.

```
getEventStatus(eventID) {
        // Use the eventID to get the participants
        // If the number of participants is less than the number of max players, then set status to Open, otherwise it is closed
        
        let eventIDCounter = 0;
        for (let i = 0; i < this.props.participants.length; i++) {
            // If the participant's eventID matches, then tally up the eventIDCounter
            if (this.props.participants[i].eventID == eventID) {
                eventIDCounter += 1;
            }            
        }        

        // Set the event's status. If max number of players is not zero, status is open
        let status = "Closed";
        let eventCopy =  this.props.events.filter(item => item.id == eventID );
        
        if (eventCopy[0].maxPlayersNeeded > 0) {
            status = "Open. " + eventIDCounter + " people playing.";
        }        

        return status;
        
    }          
```