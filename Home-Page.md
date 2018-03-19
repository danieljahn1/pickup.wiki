## Home Page
The home page contains a message and a link for a user to sign up to join the Pickup community.

* Axios is used to import the external JSON files from the local directory on componentDidMount as long as the loadedEventsJsonFile flag is false. After the load, the loadedEventsJsonFile flag gets set to true so that the data only loads once.
```
axios.get('http://localhost:8080/data/events.json')
                .then(response => {
                    // console.log(response.data.events);
                    // Add the events from the json file into the current array in redux state
                    var loadEventsArr = this.props.events.slice();

                    // Loop through the json file and push the object into the array
                    for (let i = 0; i < response.data.events.length; i++) {
                        // console.log(response.data.events[i]);
                        loadEventsArr.push(response.data.events[i]);
                    }
                    
                    // console.log(loadEventsArr);
                    
                    this.props.loadEvents(loadEventsArr);

                    // set flag to true so the json data doesn't load more than once
                    this.props.updateFlag(true);                    
                })
```