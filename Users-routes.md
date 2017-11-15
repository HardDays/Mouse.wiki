# Create User

## Description
Creates user credential for login

## Route
/users

## Method type
POST

## Parameters
No parameters

## Headers
* Content-type: application/json

## Body
User object for create method

## Result
* 200 - Ok, body: User object for get method
* 422 - Unprocessable error, body: Error object

# Create User

## Description
Creates user credential for login

## Route
/users/validate_phone

## Method type
POST

## Parameters
No parameters

## Headers
* Content-type: application/json

## Body
1. _id_ - user id, integer
2. _code_ - code from SMS, string (NO ITS "000000" BECAUSE WE HAVE NO PHONE VALIDATION YET)

## Result
* 200 - Ok, body: User object for get method
* 422 - Unprocessable error, body: Error object

# Get Me

## Description
Retrives User object of authorized user

## Route
/users/me

## Method type
GET

## Parameters
No parameters

## Headers
* Content-type: application/json
* Authorization: token

## Body
Empty

## Result
* 200 - Ok, body: User object for get method
* 403 - Unauthorized

# Update Me

## Description
Retrives User object of authorized user

## Route
/users/me

## Method type
PUT

## Parameters
No parameters

## Headers
* Content-type: application/json
* Authorization: token

## Body
User object for update methods

## Result
* 200 - Ok, body: User object for get method
* 403 - Unauthorized




