# Table of contents:
* [Home](https://gist.github.com/av0kado/468d8826b4893dc757a0a02571b8b4ef)
* [Errors](https://gist.github.com/av0kado/69410d94e44ec7e9195faeb40a457af9)
* [Phone Validation](https://gist.github.com/av0kado/d80ea0430095e9ffb06fc11050e77d46)
* [User and Token](https://gist.github.com/av0kado/5cf1d1a6714b187df561840e194aed5d)
  * [User](#user)
    * [Description](#description)
    * [Fields for body of create methods](#fields-for-body-of-create-methods)
    * [Fields for body of update methods](#fields-for-body-of-update-methods)
    * [Fields retrieved by get methods](#fields-retrieved-by-get-methods)
  * [Token](#token)
    * [Description](#description-1)
    * [Fields returned after authorization](#fields-returned-after-authorization)
* [Accounts](https://gist.github.com/av0kado/e40013f0895d0b7b1b36ca0f1f526a23)
* [Image](https://gist.github.com/av0kado/99bb5ede25920655aa300ef6be946dd2)
* [Genre](https://gist.github.com/av0kado/9c4aa2bd8ccf017a87a1aaa2f964940f)
* [Events](https://gist.github.com/av0kado/9c6425adc5a0771efc05e0eb8b586297)
* [Comment](https://gist.github.com/av0kado/ba49bfcc5db61646bc3ba54365f578b5)

  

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