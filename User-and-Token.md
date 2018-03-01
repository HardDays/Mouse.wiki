# Table of contents:
* [Home](https://github.com/HardDays/Mouse/wiki)
* [Errors](https://github.com/HardDays/Mouse/wiki/Errors)
* [Phone Validation](https://github.com/HardDays/Mouse/wiki/Phone-Validation)
* [User and Token](https://github.com/HardDays/Mouse/wiki/User-and-Token)
  * [User](#user)
    * [Description](#description)
    * [Fields for body of create methods](#fields-for-body-of-create-methods)
    * [Fields for body of update methods](#fields-for-body-of-update-methods)
    * [Fields retrieved by get methods](#fields-retrieved-by-get-methods)
  * [Token](#token)
    * [Description](#description-1)
    * [Fields returned after authorization](#fields-returned-after-authorization)
* [Artist account](https://github.com/HardDays/Mouse/wiki/Artist-account)
* [Fan account](https://github.com/HardDays/Mouse/wiki/Fan-account)
* [Venue account](https://github.com/HardDays/Mouse/wiki/Venue-account)
* [Image](https://github.com/HardDays/Mouse/wiki/Image)
* [Genre](https://github.com/HardDays/Mouse/wiki/Genre)
* [Events](https://github.com/HardDays/Mouse/wiki/Events)
* [Comment](https://github.com/HardDays/Mouse/wiki/Comment)

  

# User
 
## Description
 
Model contains user parameters for login and list of accounts
 
## Fields for body of create methods
 
1. _email_ - string, not empty
2. _password_ - string, not empty
3. _password_confirmation_ - string, optional
4. _register_phone_ - string, optional
 
## Fields for body of update methods
 
1. _email_ - string, optional
2. _password_ - string, optional
3. _password_confirmation_ - string, optional
4. _old_password_ - string, need only if you need to change user's password
 
## Fields retrieved by get methods
 
1. _id_ - integer
2. _email_ - string
3. _google_id_ - string (could be deleted soon)
4. _twitter_id_ - string (could be deleted soon)
5. _vk_id_ - string (could be deleted soon)
6. _created_at_ - timestamp
7. _updated_at_ - timestamp
8. _register_phone_ - string
9. _token_ - string, return only after creation
 
# Token
 
## Description
 
Used for authorize users, passed in "Authorization" in request
 
## Fields returned after authorization
1. _token_ - string, not empty
