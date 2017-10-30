# Get accounts

## Description
Retrieve list of accounts

## Route
/accounts

## Method type
GET

## Parameters
* extended - boolean, need extended info or not
* limit - integer
* offset - integer

## Headers
* Content-type: application/json

## Body
Empty

## Result
* 200 - Ok, body: list of Account objects for get method

# Get account

## Description
Retrieve list of my accounts

## Route
/accounts/<account_id>

## Method type
GET

## Parameters
* extended - boolean, need extended info or not, true by default

## Headers
* Content-type: application/json

## Body
Empty

## Result
* 200 - Ok, body: Account object for get method
* 404 - Not found

# Create account

## Description
Creates new account

## Route
/accounts

## Method type
POST

## Parameters
No parameters

## Headers
* Content-type: application/json
* Authorization: token

## Body
Account object for create method

## Result
* 200 - Ok, body: Account object for get method
* 422 - Unprocessable entity, body: Error object
* 401 - Unauthorized

# Get my accounts

## Description
Retrieve list of my accounts

## Route
/accounts/my

## Method type
GET

## Parameters
* extended - boolean, need extended info or not

## Headers
* Content-type: application/json
* Authorization: token

## Body
Empty

## Result
* 200 - Ok, body: list of Account objects for get method



