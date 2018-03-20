## Sign In
The sign in page logs the user into the site.

The following fields are captured on sign up:
* Email (required)
* Password (required)

#### User Input Entry
The user input is saved to the local state.
```
this.state = {
            verifyEmail: '',
            verifyPassword: '',
            redirect: false,
        }
```

This example displays the input entry for email. The value of the textbox is set to the local state's value. On change, the state is updated to the user's entry.
```
<input type="email" className="form-control" id="email" autoComplete="email" placeholder="Email" value={this.state.verifyEmail} onChange={(e) => { this.setState({ verifyEmail: e.target.value }) }} required />
```

#### Form Validation
The following fields are required.
* Email
* Password
In the userAuth function, the user will not be logged in if it does not fit the following conditionals:

* verifyEmail cannot be empty strings
* addPassword length must be at least eight digits.

```
 if (this.state.verifyEmail != '' && this.state.verifyPassword != '') 
```

#### On Login
Once the form input is valid, the user details get compared against the usersArr array in Redux to make sure it is a valid user logging in. The usersArr array copy is filtered based on the email entered.

```
var usersArrCopy = this.props.usersArr.slice();
            var objOfEmailFound = usersArrCopy.filter(item => item.email == this.state.verifyEmail)

            if (objOfEmailFound.length > 0) {
                if (objOfEmailFound[0].password == this.state.verifyPassword) {
                    this.props.sendToRedux(objOfEmailFound);
                    this.setState({ redirect: true });
                } else {
                    alert("Error: 5011 Incorrect Email or Password")
                }
            } else {
                alert("Error: 5012 Incorrect Email or Password")
            }
        } else {
            alert("Error: 5010 Please enter correct Email and Password.")
        }
```

The logged in user's details get saved to an array in Redux named loggedInUser.
```
this.props.sendToRedux(objOfEmailFound);
```

The actions to update loggedInUser in Redux are called with this dispatch:
```
const mapDispatchToProps = dispatch => {
    return {
        sendToRedux: logInUser => dispatch(userAuth(logInUser)),
    }
}
```

#### Redirection
In Redux, there is a property named eventLastViewed which saves the last page the anonymous user was trying to join. Once the user logs in, the user will be redirected to that event's page. If eventLastViewed is empty, then the user redirects to a welcome page.

```
    joinEventUrl() {
        var url = "/eventdetails/" + this.props.eventLastViewed;
        return url
    }

    render() {
        const { redirect } = this.state;
        if (redirect && this.props.eventLastViewed.length != 0) {
            return <Redirect to={this.joinEventUrl()} />
            } else if (redirect) {
                return <Redirect to="/welcome" />
            }            
```