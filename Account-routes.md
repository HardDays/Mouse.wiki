# Get accounts

## Description
Retrieve list of accounts

## Route
/accounts

## Method type
GET

## Parameters
* _extended_ - boolean, need extended info or not
* _limit_ - integer
* _offset_ - integer

## Headers
* Content-type: application/json

## Body
Empty

## Result
* 200 - Ok, body: list of Account objects for get method

# Get account

## Description
Retrieve account by id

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

# Update account

## Description
Updates existing account

## Route
/accounts/<account_id>

## Method type
PUT

## Parameters
No parameters

## Headers
* Content-type: application/json
* Authorization: token

## Body
Account object for update method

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
* _extended_ - boolean, need extended info or not

## Headers
* Content-type: application/json
* Authorization: token

## Body
Empty

## Result
* 200 - Ok, body: list of Account objects for get method

# Get followers of Account

## Description
Retrieve list of followers

## Route
/accounts/followers/<account_id>

## Method type
GET

## Parameters
* _offset_ - integer
* _limit_ - integer

## Headers
* Content-type: application/json

## Body
Empty

## Result
* 200 - Ok, body with two fields: 
1. _followers_ - array of Account objects for get method
2. _total_count_ - integer, total number of followers
* 404 - Not found

# Follow

## Description
Subscribe for account

## Route
/accounts/follow/<account_id>

## Method type
POST

## Parameters
* _account_id_ - integer, id of my account

## Headers
* Content-type: application/json
* Authorization: token

## Body
Empty

## Result
* 200 - Ok
* 401 - Unauthorized
* 404 - Not found

# Get following by Account

## Description
Retrieve list of followers

## Route
/accounts/following/<account_id>

## Method type
GET

## Parameters
* _offset_ - integer
* _limit_ - integer

## Headers
* Content-type: application/json

## Body
Empty

## Result
* 200 - Ok, body with two fields: 
1. _following_ - array of Account objects for get method
2. _total_count_ - integer, total number of followers
* 404 - Not found

# Unfollow

## Description
Unubscribe from account

## Route
/accounts/unfollow/<account_id>

## Method type
DELETE

## Parameters
* _account_id_ - integer, id of my account

## Headers
* Content-type: application/json
* Authorization: token

## Body
Empty

## Result
* 200 - Ok
* 401 - Unauthorized
* 404 - Not found

# Get images of Account

## Description
Retrieve list of images

## Route
/accounts/images/<account_id>

## Method type
GET

## Parameters
* _offset_ - integer
* _limit_ - integer

## Headers
* Content-type: application/json

## Body
Empty

## Result
* 200 - Ok, body with two fields: 
1. _images_ - array of integers with ids of images
2. _total_count_ - integer, total number of images
* 404 - Not found

# Upload image to Account

## Description
Upload image to Account

## Route
/accounts/images/<account_id>

## Method type
POST

## Parameters
No parameters

## Headers
* Content-type: application/json
* Authorization: token

## Body
Image body for create methods

## Result
* 200 - Ok
* 401 - Unauthorized
* 404 - Not found