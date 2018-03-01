# Table of contents:
* [Home](https://github.com/HardDays/Mouse/wiki)
* [Errors](https://github.com/HardDays/Mouse/wiki/Errors)
  * [Error](#error)
    * [Description](#description)
    * [Fields](#fields)
* [Phone Validation](https://github.com/HardDays/Mouse/wiki/Phone-Validation)
* [User and Token](https://github.com/HardDays/Mouse/wiki/User-and-Token)
* [Artist account](https://github.com/HardDays/Mouse/wiki/Artist-account)
* [Fan account](https://github.com/HardDays/Mouse/wiki/Fan-account)
* [Venue account](https://github.com/HardDays/Mouse/wiki/Venue-account)
* [Image](https://github.com/HardDays/Mouse/wiki/Image)
* [Genre](https://github.com/HardDays/Mouse/wiki/Genre)
* [Events](https://github.com/HardDays/Mouse/wiki/Events)
* [Comment](https://github.com/HardDays/Mouse/wiki/Comment)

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
