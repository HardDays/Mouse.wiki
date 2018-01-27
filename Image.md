# Table of contents:
* [Home](https://gist.github.com/av0kado/468d8826b4893dc757a0a02571b8b4ef)
* [Errors](https://gist.github.com/av0kado/69410d94e44ec7e9195faeb40a457af9)
* [Phone Validation](https://gist.github.com/av0kado/d80ea0430095e9ffb06fc11050e77d46)
* [User and Token](https://gist.github.com/av0kado/5cf1d1a6714b187df561840e194aed5d)
* [Accounts](https://gist.github.com/av0kado/e40013f0895d0b7b1b36ca0f1f526a23)
* [Image](https://gist.github.com/av0kado/99bb5ede25920655aa300ef6be946dd2)
  * [Image](#image)
    * [Description](#description)
    * [Fields for create methods](#fields-for-create-methods)
    * [Fields for get methods](#fields-for-get-methods)
* [Genre](https://gist.github.com/av0kado/9c4aa2bd8ccf017a87a1aaa2f964940f)
* [Events](https://gist.github.com/av0kado/9c6425adc5a0771efc05e0eb8b586297)
* [Comment](https://gist.github.com/av0kado/ba49bfcc5db61646bc3ba54365f578b5)

# Image
 
## Description
 
Image object
 
## Fields for create methods
1. _image_ - string, not empty, base64 of image
 
## Fields for get methods
 
1. _id_ - integer, id of image
2. _base64_ - string, base64 of image
3. _account_id_ - integer
4. _created_at_ - timestamp
5. _updated_at_ - timestamp