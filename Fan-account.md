# Table of contents:
* [Home](https://github.com/HardDays/Mouse/wiki)
* [Errors](https://github.com/HardDays/Mouse/wiki/Errors)
* [Phone Validation](https://github.com/HardDays/Mouse/wiki/Phone-Validation)
* [User and Token](https://github.com/HardDays/Mouse/wiki/User-and-Token)
* [Fan account](#fan-account)
  * [Description](#description)
  * [Fields for body of create methods](#fields-for-body-of-create-methods)
  * [Fields for body of update methods](#fields-for-body-of-update-methods)
  * [Fields retrieved by get methods](#fields-retrieved-by-get-methods)
* [Venue account]((https://github.com/HardDays/Mouse/wiki/Venue-account)
* [Artist account]((https://github.com/HardDays/Mouse/wiki/Artist-account)
* [Image](https://github.com/HardDays/Mouse/wiki/Image)
* [Genre](https://github.com/HardDays/Mouse/wiki/Genre)
* [Events](https://github.com/HardDays/Mouse/wiki/Events)
* [Comment](https://github.com/HardDays/Mouse/wiki/Comment)
  

# Fan account
 
## Description
 
Model describes fan account
 
## Fields for body of create methods
 
1. _id_ - integer
2. _user_name_ - string
3. _display_name_ - string
4. _phone_ - string
5. _image_ - string, base64 of image
6. _account_type_ - string, equals to "fan"
7. _bio_ - string
8. _address_ - string
8. _lat_ - float
10. _lng_ - float
11. _genres_ - array of strings, each string could be: "rock", "pop", "jazz", "rap", (see full list in Genres route)
12. _video_links_ - array of links to videos
 
## Fields for body of update methods
 
1. _user_name_ - string
2. _display_name_ - string
3. _phone_ - string
4. _image_ - string, base64 of image
5. _bio_ - string
6. _address_ - string
7. _lat_ - float
8. _lng_ - float
9. _genres_ - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... (see full list in Genres route)
10. _video_links_ - array of links to videos
 
## Fields retrieved by get methods
 
Base fields:
 
1. _id_ - integer
2. _user_name_ - string
3. _display_name_ - string
4. _phone_ - string
5. _image_id_ - integer
6. _account_type_ - string, equals to "fan"
7. _created_at_ - timestamp
8. _updated_at_ - timestamp
9. _followers_count_ - integer
10. _following_count_ - integer
11. _video_links_ - array of links to videos
 
Extended fields:
 
12. _bio_ - string
13. _address_ - string
14. _lat_ - float
15. _lng_ - float
16. _genres_ - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... (see full list in Genres route)
