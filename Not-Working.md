# CreateAccount

For the create account, we couldn't successfully redirect the user to login page if they enter a username/email that already exists but the code works in that it doesn't add a user to the database if it already exists. The code for this is in the saveCustomerToMongoDB function in controllers/database.js

### Login 

For logging in, we couldn't properly get the site to redirect when entering an existing user's information. It is meant to redirect to the login page and greet the user with a message that they have successfully logged in. The code for this is in routes/loginSuccess.js as well as controllers/database.js in the checkLogin function.

# Cart

Add to cart is saved to the database instead of locally and doesn't reset when a new login is adding to cart. The shopping cart prints out a table of what is in the database instead of getting it from sessions. 
