Demonstration of user creation in MongoDB

[Create Account](https://youtu.be/dFO6Ejp8ZQ4)

This demo shows the before and after of adding a new user to MongoDB. A user is created and added successfully when one doesn't already exist. When a user does exist, the info provided by the user is not stored in the DB. 

For the create account, we couldn't successfully redirect the user to page if they enter a username/email that already exists but the code works in that it doesn't add a user to the database if it exists.

### Login Issues

For logging in, we couldn't properly get the site to redirect when entering the information of an existing user. It is meant to redirect to the login page but greet the user with a message that they have successfully logged in.