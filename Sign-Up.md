## Sign Up
The sign up page adds a new user account to the site.

The following fields are captured on sign up:
* Full name (required)
* Birth date
* Gender
* Zip Code (required)
* Email (required)
* Password (required)

#### User Input Entry
The user input is saved to the local state.
```
this.state = {
            usersArr: [],
            addName: '',
            addDob: '',
            addGender: '',
            addZip: '',
            addEmail: '',
            addPassword: '',
            imageurl: '',
            redirect: false,
        }
```

This example displays the input entry for full name. The value of the textbox is set to the local state's value. On change, the state is updated to the user's entry.
```
<input type="text" className="form-control" id="add-name" autoComplete="name" placeholder="Full Name" value={this.state.addName} onChange={(e) => { this.setState({ addName: e.target.value }) }} required />
```

#### Form Validation
The following fields are required.
* Full name
* Zip Code
* Email
* Password

In the userCreate function, the user will not be created if it does not fit the following conditionals:
* addname and addzip and addEmail cannot be empty strings
* addPassword length must be at least eight digits.

```
userCreate() {
        if (this.state.addname != '' && this.state.addZip != '' && this.state.addEmail != '' && this.state.addPassword.length > 7) {
```

#### User Account Creation
Once the form input is valid, the user details get inserted into a copy of the usersArr from Redux and updates it. 
```
var usersArrCopy = this.state.usersArr.slice();
            usersArrCopy.unshift({
                id: uniqid(),
                name: this.state.addName,
                dob: this.state.addDob,
                gender: this.state.addGender,
                zip: this.state.addZip,
                email: this.state.addEmail,
                password: this.state.addPassword,
                imageurl: '../../images/anon-player.jpg'
            })
            this.props.createNewUserRedux(usersArrCopy);
            this.props.logInNewUserRedux(usersArrCopy);
            this.setState({ redirect: true });
```

The actions to update usersArr in Redux are called with this dispatch:
```
const mapDispatchToProps = dispatch => {
    return {
        createNewUserRedux: newUser => dispatch(userCreate(newUser)),
        logInNewUserRedux: newUser => dispatch(userAuth(newUser)),
    }
}
```

#### Redirection
In Redux, there is a property named eventLastViewed which saves the last page the anonymous user was trying to join. Once the account is created, the user will be redirected to that event's page. If eventLastViewed is empty, then the user redirects to a welcome page.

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
