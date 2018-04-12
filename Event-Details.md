## Event Details
The event details page displays additional details of an event. It also displays the event creator, participants and a map of the location. The user can also join the event as a participant.


#### Event Details
The events are loaded from the seed data stored in Redux. The data is filtered based on the eventID that was passed to the page from the URL.
```
const MapStateToProps = state => {
    return {
        events: state.events,

 this.props.events
            .filter(item => item.id == this.props.match.params.eventId)
            .map((item, index) => (
```

#### Join Event
In order to join the event, the user must be logged in. The user cannot join the event if they are the creator or if they are already a participant. When the user joins, their userID along with the eventID are stored into the participants array in Redux.

```
// Make sure the user isn't already joined to the event
      // Filter the redux participants array by the eventID
      var eventArr = this.props.participants.filter(item => item.eventID == eventID);
      
      var partOfEvent = false;
      // If user is part of the event then flag true
      for (var i = 0; i < eventArr.length; i++) {
    
        if (eventArr[i].userId == this.props.loggedInUser[0].id) {
          // UserID found. Flag the user
          // console.log("UserID already joined: " + eventArr[i].userId);
          partOfEvent = true;
        }    
      }

      if (partOfEvent) {
        // User is already a participant. Send alert
        alert("You are already signed up to play in this event.");
      }
      else {
        // User is not a participant, Add the userID/eventID association to the participants array
        var confirmEvent = false;
        confirmEvent = confirm("Would you like to join this game?");

        if (confirmEvent) {
          // Add the user as a participant
          var participantsArr = this.props.participants.concat( {
              userId: this.props.loggedInUser[0].id,
              eventID: eventID
            }
          )

          // Update particpants in redux
          this.props.addParticipant(participantsArr);

          // Update the number of participants. Subtract by max by one
          var getEventCopy = this.props.events.filter( (item) => item.id == eventID );

          // console.log(getEventCopy);
          getEventCopy[0].maxPlayersNeeded -= 1;

          // If the max players is 0, then disable the "Join Now" button
          if (getEventCopy[0].maxPlayersNeeded == 0) {
            this.setState({
              eventStatus: "This event is full.",
              joinButtonDisabled: true
            })
          }
        }
      }
```

#### Display Attendees
The users who joined the event are displayed in a section below the event details. It looks through the participants array and looks for the eventID.
```
displayAttendees(eventID) {
    // Use the participants array to get the people who are playing in the event
    let players = [];

    for (let i = 0; i < this.props.participants.length; i++) {

        if (this.props.participants[i].eventID == eventID) {
            // For all userIDs that are playing, find their respective record in the usersArr and store into players array            
            // Filter the usersArr by id and push into the players array
            let usersArrCopy = this.props.usersArr.filter((item) => item.id == this.props.participants[i].userId )
            players.push(usersArrCopy[0]);            
        }
    }
    
    // Create the participating players' cards
    if (players.length == 0) {
      // No players. Display a message
      return <div className="col-md-6">
          <p>Be the first one to join! No players are signed up for this event.</p>  
        </div>
    }

    return players.map ( (item, index) =>
        <div className="col-md-2 row playerCard" key={index}>
          {/* <img src="../../images/anon-player.jpg" width="75" className="img-circle img-responsive" /> */}
          <img src={ item.imageurl } width="75" className="img-circle img-responsive playersImage" />
          { item.name }        
        </div>
    )
  }         
```

The organizer is found from the organizers array in Redux. If the eventID is found, it displays the associated organizer.
```
getOrganizer(eventID) {
    // Get the organizer from redux
    var organizerID = this.props.organizers.filter( item => item.eventID == eventID  );

    // Once you have the organizer's userID, get the user from the usersArr and display
    var organizerUser = this.props.usersArr.filter( item => item.id == organizerID[0].userId );

    return organizerUser.map ( (item, index) =>
        <div className="col-md-4 row organizerCard" key={index}>
          {/* <img src="../../images/anon-player.jpg" width="75" className="img-circle img-responsive" /> */}
          <img src={ item.imageurl } width="75" className="img-circle img-responsive playersImage" />
          { item.name }        
        </div>
    )
  }
```