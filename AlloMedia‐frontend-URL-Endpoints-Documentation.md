# Endpoints
## User Authentication Endpoints
### Register a new user
* URL Endpoint: /register
* Description: Allow user to register a new account after inserting the requirement information
* Response:
    > Successful registration: User created successfully, and he will give you an alert to check your email to verify your email <br>
    > Registration failure: Validation errors or an existing user with the same email. <br>

* URL Endpoint: /login
* Description: after finishing the operation of registration he can login using the account he created 
* Response: 
    > Successful login: User logged in successfully<br>
    > login failure: Validation errors or no user found with that email. <br>

* URL Endpoint: /forgetpassword
* Description: after forgetting your password you can type your email in and receive a reset password link in your email to reset password
* Response: 
    > Successful email sending: check your email for reset your password<br>
    > Email sending failure: Validation errors or no user found with that email. <br>

* URL Endpoint: /resetpassword
* Description: 
* Response: