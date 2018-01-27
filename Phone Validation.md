# Table of contents:
* [Home](https://gist.github.com/av0kado/468d8826b4893dc757a0a02571b8b4ef)
* [Errors](https://gist.github.com/av0kado/69410d94e44ec7e9195faeb40a457af9)
* [Phone Validation](https://gist.github.com/av0kado/d80ea0430095e9ffb06fc11050e77d46)
  * [Phone Code](#phone-code)
    * [Description](#description)
    * [Fields retrieved by get method](#fields-retrieved-by-get-method)
  * [Phone validation](#phone-validation)
    * [Description](#description-1)
    * [Fields retrieved by get method](#fields-retrieved-by-get-method-1)
* [User and Token](https://gist.github.com/av0kado/5cf1d1a6714b187df561840e194aed5d)
* [Accounts](https://gist.github.com/av0kado/e40013f0895d0b7b1b36ca0f1f526a23)
* [Image](https://gist.github.com/av0kado/99bb5ede25920655aa300ef6be946dd2)
* [Genre](https://gist.github.com/av0kado/9c4aa2bd8ccf017a87a1aaa2f964940f)
* [Events](https://gist.github.com/av0kado/9c6425adc5a0771efc05e0eb8b586297)
* [Comment](https://gist.github.com/av0kado/ba49bfcc5db61646bc3ba54365f578b5)

# Phone code
## Description
 
Model contains phone code parameters
 
## Fields retrieved by get method
 
1. _name_ - string (name of the country)
2. _dial_code_ - string
3. _code_ - string
 
# Phone validation
 
## Description
 
Model contains information about is the phone validated
 
## Fields retrieved by get method
 
1. _id_ - integer
2. _phone_ - string
3. _is_validated_ - boolean
4. _created_at_ - timestamp
5. _updated_at_ - timestamp