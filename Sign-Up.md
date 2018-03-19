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