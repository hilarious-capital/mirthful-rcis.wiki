Authentication should be as integrated with the school system as possible because I do not want people to have to remember yet another set of credentials. Additionally, I do not want to deal with password resets.

However, each school has its own authentication mechanism, so there is no way I can write some code that will cover all the cases. My best bet is to write the authentication code on a case-by-case basis. The authentication module should be as "plug-and-play" as possible. Meaning if I get a new school as a client I should only need to write an authentication function specific to that school that will not be checked in to source control.

For this to work, I need to define an interface for this function

_Inputs_
- Username: The username that was entered
- Password: The password that was entered

_Outputs_
An object with the following fields:
- user_id
- username
- firstname
- lastname
- role


The function should do whatever it needs to determine if the username and password combination is valid then return the required object. If the credentials are not valid, the function must raise an Error. 

This has the interesting side effect that the `users` table will be populated as people log into the system. If the function returns a user object, we assume it is a valid user so we add a record for it if it doesn't already exist.


Getting this to be plug-and-play could be as simple as requiring there to be python file called "schoool_authenticator.py" for example, that will be imported by the core authentication code. The checked-in version will use some simple scheme to demonstrate that it works, but each school's file would be custom-written for the login system they have in place.