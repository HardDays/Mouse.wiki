# Table of contents:
* [Home](https://gist.github.com/av0kado/468d8826b4893dc757a0a02571b8b4ef)
* [Errors](https://gist.github.com/av0kado/69410d94e44ec7e9195faeb40a457af9)
  * [Error](#error)
    * [Description](#description)
    * [Fields](#fields)
* [Phone Validation](https://gist.github.com/av0kado/d80ea0430095e9ffb06fc11050e77d46)
* [User and Token](https://gist.github.com/av0kado/5cf1d1a6714b187df561840e194aed5d)
* [Accounts](https://gist.github.com/av0kado/e40013f0895d0b7b1b36ca0f1f526a23)
* [Image](https://gist.github.com/av0kado/99bb5ede25920655aa300ef6be946dd2)
* [Genre](https://gist.github.com/av0kado/9c4aa2bd8ccf017a87a1aaa2f964940f)
* [Events](https://gist.github.com/av0kado/9c6425adc5a0771efc05e0eb8b586297)
* [Comment](https://gist.github.com/av0kado/ba49bfcc5db61646bc3ba54365f578b5)

# Error
 
## Description
 
Object returned in body in case of error or incorrect input
 
## Fields
 
Fields are wrong names of models that yields error:
 
1. _field_1_ - list of errors
2. _field_2_ - list of errors
3. _field_n_ - list of errors
 
Possible errors:
 
1. _EMPTY_FIELD_ - value should be not null
2. _TOO_SHORT_ - small length
3. _TOO_LONG_ - too long
4. _INVALID_ - not valid
5. _ALREADY_TAKEN_ - value already exists
6. _NOT_MATCHED_ - sent values not matched (passwords, etc)
 
**Example**: if user input email that already used and short password, the body will be:
``` javascript
{
 
   "email": ["ALREADY_TAKEN"],
 
   "password": ["TOO_SHORT"]
 
}
```