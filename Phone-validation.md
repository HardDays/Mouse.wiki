# Start validation

## Description
Request code for validation

## Route
/phone_validations

## Method type
POST

## Parameters
No parameters

## Headers
* Content-type: application/json

## Body
1. _phone_ - phone to register, string, not empty

## Result
* 200 - Ok
* 422 - Unprocessable error, body: Error object

# End validation

## Description
Send validation code from SMS

## Route
/phone_validations

## Method type
PUT

## Parameters
No parameters

## Headers
* Content-type: application/json

## Body
1. _phone_ - phone to register, string, not empty
2. _code_ - code, string, not empty

## Result
* 200 - Ok
* 422 - Unprocessable error, body: Error object
