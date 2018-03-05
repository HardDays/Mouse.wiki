# Table of contents:
* [Home](https://github.com/HardDays/Mouse/wiki)
* [Errors](https://github.com/HardDays/Mouse/wiki/Errors)
* [Phone Validation](https://github.com/HardDays/Mouse/wiki/Phone-Validation)
* [User and Token](https://github.com/HardDays/Mouse/wiki/User-and-Token)
* [Fan account](https://github.com/HardDays/Mouse/wiki/Fan-account)
* [Venue account](https://github.com/HardDays/Mouse/wiki/Venue-account)
* [Artist account](#artist-account)
  * [Description](#description-2)
  * [Fields for body of create methods](#fields-for-body-of-create-methods-2)
  * [Fields for body of update methods](#fields-for-body-of-update-methods-2)
  * [Fields retrieved by get methods](#fields-retrieved-by-get-methods-2)
* [Image](https://github.com/HardDays/Mouse/wiki/Image)
* [Genre](https://github.com/HardDays/Mouse/wiki/Genre)
* [Events](https://github.com/HardDays/Mouse/wiki/Events)
* [Comment](https://github.com/HardDays/Mouse/wiki/Comment)

# Artist account
 
## Description
 
Model describes artist account
 
## Fields for body of create methods
 
1. _user_name_ - string
2. _display_name_ - string
3. _phone_ - string
4. _image_ - string, base64 of image
5. _account_type_ - string, equals to "artist"
6. _about_ - string
7. _genres_ - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... (see full list in Genres route)
8. _price_ - integer
9. _lat_ - float (MUST be filled for search)
10. _lng_ - float (MUST be filled for search)
11. _address_ - string
12. _video_links_ - array of links to videos
13. _is_price_private_ - boolean 
14. _technical_rider_ - string
15. _stage_rider_ - string 
16. _backstage_rider_ - string
17. _first_name_ - string
18. _last_name- - string
19. _hospitality_ - string
20. _audio_links_ - array of links to audios
21. _available_dates_ - array of available dates objects [{'begin_date': '', 'end_date': '', {...}]
22. _facebook_ - string
23. _twitter_ - string
24. _instagram_ - string
25. _snapchat_ - string
26. _spotify_ - string
27. _soundcloud_ - string
28. _youtube_ - string
 
 
## Fields retrieved by get methods
 
Base fields:
 
1. _id_ - integer
2. _user_name_ - string
3. _display_name_ - string
4. _phone_ - string
5. _image_id_ - integer
6. _account_type_ - string, equals to "artist"
7. _created_at_ - timestamp
8. _updated_at_ - timestamp
9. _followers_count_ - integer
10. _following_count_ - integer
11. _video_links_ - array of links to videos
 
Extended fields:
 
12. _about_ - string
13. _genres_ - array of strings, each string could be: "rock", "pop", "jazz", "rap" ... (see full list in Genres route)
14. _price_ - integer
15. _lat_ - float
16. _lng_ - float
17. _address_ - string
18. _is_price_private_ - boolean 
19. _technical_rider_ - string
20. _stage_rider_ - string 
21. _backstage_rider_ - string
22. _first_name_ - string
23. _last_name- - string
24. _hospitality_ - string
25. _audio_links_ - array of links to audios
26. _available_dates_ - array of available dates objects [{'begin_date': '', 'end_date': '', {...}]
27. _facebook_ - string
28. _twitter_ - string
29. _instagram_ - string
30. _snapchat_ - string
31. _spotify_ - string
32. _soundcloud_ - string
33. _youtube_ - string
