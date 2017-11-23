# Authorize by email and password

## Description
Authorize by username and password

## Route
/auth/login

## Method type
POST

## Parameters
No parameters

## Headers
* Content-type: application/json

## Body
JSON object with two parameters:
* _user_name_ - string (could be only user_name or email)
* _email_ - string (could be only user_name or email)
* _password_ - password

## Result
* 200 - Ok, body: Token object
* 401 - Unauthorized

# Authorize by google credentials

## Description
Authorize by google

## Route
/auth/google

## Method type
POST

## Parameters
No parameters

## Headers
* Content-type: application/json

## Body
JSON object with one parameters:
* _authorization_code_ - string, code returned by authorization from google

## Result
* 200 - Ok, body: Token object
* 401 - Unauthorized

# Authorize by twitter credentials

## Description
Authorize by twitter

## Route
/auth/twitter

## Method type
POST

## Parameters
No parameters

## Headers
* Content-type: application/json

## Body
JSON object with one parameters:
* _access_token_ - string, access token from twitter
* _access_token_secret_ - string, access token secret from twitter

## Result
* 200 - Ok, body: Token object
* 401 - Unauthorized
