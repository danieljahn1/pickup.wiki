## Nav Bar
The navigation is broken down into the following components:
* nav-bar
* menu
* nav-anon
* nav-known

### Nav-bar
NavBar is the main component that gets rendered in container.js. If the user is anonymous, the logo links to the home page. If the user is authenticated, then the logo links to the welcome page.

### Menu
Menu is the component that decides which navigation menu gets displayed, NavAnon (for anonymous users) or NavKnown (for authenticated users).
If the loggedInUser array (from Redux) contains data, then there is an authenticated user and it will display NavKnown, otherwise it displays NavAnon.
```
render() {
        if (this.props.loggedInUser.length == 0) {
            return (
                <NavAnon />
            )
        } else {
            return (
                <NavKnown />
            )
        }
    }
```

### Nav-anon
The anonymous menu displays view events, create events, sign in and sign up.

There is a modal for the sign in that also follows the login process from the [Sign In page](https://github.com/danieljahn1/pickup/wiki/Sign-In).

```
<a href="#openModal" className="btn btn-warning pull-right">SIGN IN</a>

<div id="openModal" className="modalDialog">
                    <div>
                        <a href="#close" title="Close" className="close">X</a>
                        <h3>Sign in with your account</h3>
                        <h1></h1>
                        <form>
                            <div className="form-group">
                                {/* <label htmlFor="email-modal">Email</label> */}
                                <input type="email" className="form-control" id="email-modal" autoComplete="email" placeholder="Email" value={this.state.verifyEmail} onChange={(e) => { this.setState({ verifyEmail: e.target.value }) }} required />
                            </div>
                            <h1></h1>
                            <div className="form-group">
                                {/* <label htmlFor="password-modal">Password</label> */}
                                <input type="password" className="form-control" id="password-modal" autoComplete="current-password" placeholder="Password" value={this.state.verifyPassword} onChange={(e) => { this.setState({ verifyPassword: e.target.value }) }} required />
                            </div>
                            <h1></h1>
                            <button href="#close" type="submit" className="btn btn-success btn-block" onClick={this.userAuth.bind(this, this.state)}>Sign In</button>
                        </form>
                    </div>
                </div>

userAuth() {
        if (this.state.verifyEmail != '' && this.state.verifyPassword != '') {
            var usersArrCopy = this.props.usersArr.slice();
            var objOfEmailFound = usersArrCopy.filter(item => item.email == this.state.verifyEmail)

            if (objOfEmailFound.length > 0) {
                if (objOfEmailFound[0].password == this.state.verifyPassword) {
                    this.props.sendToRedux(objOfEmailFound);
                    this.props.history.push("/welcome");
                } else {
                    alert("Error: 5011 Incorrect Email or Password")
                }
            } else {
                alert("Error: 5012 Incorrect Email or Password")
            }
        } else {
            alert("Error: 5010 Please enter correct Email and Password.")
        }
    }
```

### Nav-known
The nav known menu displays view events, create events, view profile and log out buttons.

The logout button removes the user from the loggedInUser array from Redux and leaves it empty until the next user login.

```
<Link to="/"><button type="button" className="btn btn-success pull-right" onClick={this.logout.bind(this)}>LOG OUT, {this.props.loggedInUser[0].email} ?</button></Link>

logout() {
        var loggedInUserCopy = this.props.loggedInUser.slice();
        loggedInUserCopy.splice(0, 1);
        this.props.sendToRedux(loggedInUserCopy);
        this.props.history.push("/signup");
    }

const mapDispatchToProps = dispatch => {
    return {
        sendToRedux: logOutUser => dispatch(userLogOut(logOutUser)),
    }
}

```
