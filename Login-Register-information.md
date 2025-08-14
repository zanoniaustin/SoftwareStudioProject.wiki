Things to do:
* On invalid email input make box red with error message and disable button for both login/register - DONE
* Add requirements for password input, thinking maybe alpha upper lower, 1 numeric, and minimum 8 characters
> And again red box error message with details of password requirements, and disable register button
* Username minimum of 4 characters with no special characters, only numeric and alpha
* Password hashing
> Will need to be done in the server side
* Initial will be storing username and hashed passwords in just local doc file
* Fix Logout functionality to return you to home page
* Update login to confirm from file/database on valid login (currently just hard coded) - DONE locally
> TODO switch to calling backend
* Since we have Username and email update Login to work for either and update the verbiage on page
* In register make sure both email and username are unique and not already existing, will be triggered on register button press
* On login page add button that takes you to Register page and same with Register page to Login page


Some potential things to add:
* Switch storing of username hash password to sqlite database or whatever if we already have database connection by then
* Email confirmation, so generate email and send on register
* Add ability to update username/password/email
* Add in forgot password functionality 

