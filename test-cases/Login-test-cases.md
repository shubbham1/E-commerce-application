E-Commerce Application  Login Test Cases

Module: User Login
Objective: Verify that registered users can log in successfully and invalid login attemps are handeled correctly.

TC_LOGIN_001- Login with valid credentials
Precondition: User has an active registered account
Test Data: Valid email and valid password
Steps: 
Open the login page.
Enter a registered email address
Enter the correct password
Click the login button
Expected result: User should log in successfully and be redirected to the approriate page.

TC_LOGIN_002- Login with invalid password
Test data : valid email and incorrect password
Steps: Ooen the login page.
Enter a registered email address
Enter an incorrect password
Click the login button
Expedted Result: Login should fail, an appropriate message should appear, and the user should remain on the login page without being redirected to the dashboard

TC_LOGIN_003- Login with unregistered email
Test Data: Unregistered email and any password
Steps: 
Open the login page.
Enter an unregistered email.
Enter a password
Click the login button
Expected Result: Login should fail an appropriate error message should appear, and the user should not be logged in.

TC_LOGIN_004- Login with empty fields
Test Data: Email and password left blank.
Steps:
Open the login page.
Leave both field empty
CLick the login button
Expected Result: Required-field validation message should appear for both email and password fields, and login should not proceed.

TC_LOGIN_005 -Login with empty password
Test Data: Valid email and blank password
Steps: 
Open the login page.
Enter a registered email
Leave the password field empty
Click the login button.
Expected Result: A required-field validation message should appear for the password field, and the user should remain on the login page.
