# Get image

## Description
Get image object

## Route
/images/<image_id>

## Method type
GET

## Parameters
No parameters

## Headers
* Content-type: application/json

## Body
Empty

## Result
* 200 - Ok, body: Image object for get method
* 404 - Not found

# Delete image

## Description
Delete image

## Route
/images/<image_id>

## Method type
DELETE

## Parameters
No parameters

## Headers
* Content-type: application/json
* Authorization: token

## Body
Empty

## Result
* 200 - Ok
* 401 - Unauthorized
* 404 - Not found