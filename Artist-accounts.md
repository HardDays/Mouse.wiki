# Table of contents:
* [Home](https://github.com/HardDays/Mouse/wiki)
* [Errors](https://github.com/HardDays/Mouse/wiki/Errors)
* [Phone Validation](https://github.com/HardDays/Mouse/wiki/Phone-Validation)
* [User and Token](https://github.com/HardDays/Mouse/wiki/User-and-Token)
* [Accounts](https://github.com/HardDays/Mouse/wiki/Accounts)
  * [Fan account](#fan-account)
    * [Description](#description)
    * [Fields for body of create methods](#fields-for-body-of-create-methods)
    * [Fields for body of update methods](#fields-for-body-of-update-methods)
    * [Fields retrieved by get methods](#fields-retrieved-by-get-methods)
  * [Venue account](#venue-account)
    * [Description](#description-1)
    * [Fields for body of create methods](#fields-for-body-of-create-methods-1)
    * [Fields for body of update methods](#fields-for-body-of-update-methods-1)
    * [Fields retrieved by get methods](#fields-retrieved-by-get-methods-1)
  * [Artist account](#artist-account)
    * [Description](#description-2)
    * [Fields for body of create methods](#fields-for-body-of-create-methods-2)
    * [Fields for body of update methods](#fields-for-body-of-update-methods-2)
    * [Fields retrieved by get methods](#fields-retrieved-by-get-methods-2)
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
 
# Venue account
 
## Description
 
Model describes venue account
 
## Fields for body of create methods
 
1. _user_name_ - string, not empty
2. _display_name_ - string, optional
3. _phone_ - string, optional
4. _image_ - string, base64 of image
5. _account_type_ - string, equals to "venue"
6. _address_ - string, optional, should be address or lat with lng only, or nothing
7. _lat_ - float, optional, should be address or lat with lng only, or nothing
8. _lng_ - float, optional, should be address or lat with lng only, or nothing
9. _description_ - string, optional
10. _phone_ - string, optional
11. _fax_ - string, optional
12. _bank_name_ - string, optional
13. _account_bank_number_ - string, optional
14. _account_bank_routing_number_ - string, optional
15. _capacity_ - integer, optional, should be greater than zero
16. _num_of_bathrooms_ - integer, optional, should be greater or equal to zero
17. _min_age_ - integer, optional, should be greater than zero
18. _venue_type_ - string, optional, could be "night_club", "concert_hall", "event_space", "theatre", "additional_room", "stadium_arena", "outdoor_space", "private_residence", "other"
19. _has_bar_ - boolean, optional
20. _located_ - string, optional, could be "indoors", "outdoors", "other_location"
21. _dress_code_ - string, optional
22. _has_vr_ - boolean, optional
23. _audio_description_ - string, optional
24. _lighting_description_ - string, optional
25. _stage_description_ - string, optional
26. _emails_ - array of objects, each object has two fields:
_name_ - string, optional
_email_ - string, optional
27. _office_hours_ - array of objects, each object has 3 fields:
_begin_time_ - time in format "hh:mm", optional
_end_time_ - time in format "hh:mm", optional
_day_ - string, could be "Sunday", "Monday", "Tuesday", ...
28. _operating_hours_ - array of objects, each object has 3 fields:
_begin_time_ - time in format "hh:mm", optional
_end_time_ - time in format "hh:mm", optional
_day_ - string, could be "Sunday", "Monday", "Tuesday", ...
29. _dates_ - array of objects, each object has 5 fields:
_begin_date_ - date in format "dd.mm.yyyy", optional
_end_date_ - date in format "dd.mm.yyy", optional
_is_available_ - boolean, optional
_price_ - integer, optional
_booking_notice_ - string, could be "same_day", "one_day", "two_seven_days"
30. _video_links_ - array of links to videos
 
## Fields for body of update methods
 
1. _user_name_ - string, not empty
2. _display_name_ - string, optional
3. _phone_ - string, optional
4. _image_ - string, base64 of image, optional
6. _address_ - string, optional, should be address or lat with lng only, or nothing
7. _lat_ - float, optional, should be address or lat with lng only, or nothing
8. _lng_ - float, optional, should be address or lat with lng only, or nothing
9. _description_ - string, optional
10. _phone_ - string, optional
11. _fax_ - string, optional
12. _bank_name_ - string, optional
13. _account_bank_number_ - string, optional
14. _account_bank_routing_number_ - string, optional
15. _capacity_ - integer, optional
16. _num_of_bathrooms_ - integer, optional, should be greater or equal to zero
17. _min_age_ - integer, optional, should be greater than zero
18. _venue_type_ - string, optional, could be "night_club", "concert_hall", "event_space", "theatre", "additional_room", "stadium_arena", "outdoor_space", "private_residence", "other"
19. _has_bar_ - boolean, optional
20. _located_ - string, optional, could be "indoors", "outdoors", "other_location"
21. _dress_code_ - string, optional
22. _has_vr_ - boolean, optional
23. _audio_description_ - string, optional
24. _lighting_description_ - string, optional
25. _stage_description_ - string, optional
26. _emails_ - array of objects, optional, each object has two fields:
_name_ - string, optional
_email_ - string, optional
27. _office_hours_ - array of objects, optional, each object has 3 fields:
_begin_time_ - time in format "hh:mm", optional
_end_time_ - time in format "hh:mm", optional
_day_ - string, could be "Sunday", "Monday", "Tuesday", ...
28. _operating_hours_ - array of objects, optional, each object has 3 fields:
_begin_time_ - time in format "hh:mm", optional
_end_time_ - time in format "hh:mm", optional
_day_ - string, could be "Sunday", "Monday", "Tuesday", ...
29. _dates_ - array of objects, optional, each object has 5 fields:
_begin_date_ - date in format "dd.mm.yyyy", optional
_end_date_ - date in format "dd.mm.yyy", optional
_is_available_ - boolean, optional
_price_ - integer, optional
_booking_notice_ - string, optional, could be "same_day", "one_day", "two_seven_days"
30. _video_links_ - array of links to videos
 
## Fields retrieved by get methods
 
Base fields:
 
1. _id_ - integer
2. _user_name_ - string
3. _display_name_ - string
4. _phone_ - string
5. _image_id_ - integer
6. _account_type_ - string, equals to "venue"
7. _created_at_ - timestamp
8. _updated_at_ - timestamp
9. _followers_count_ - integer
10. _following_count_ - integer
11. _video_links_ - array of links to videos
 
Extended fields:
 
12. _address_ - string
13. _lat_ - float
14. _lng_ - float
15. _description_ - string
16. _phone_ - string
17. _fax_ - string
18. _bank_name_ - string
19. _account_bank_number_ - string
20. _account_bank_routing_number_ - string
21. _capacity_ - integer
22. _num_of_bathrooms_ - integer
23. _min_age_ - integer
24. _venue_type_ - string,could be "night_club", "concert_hall", "event_space", "theatre", "additional_room", "stadium_arena", "outdoor_space", "private_residence", "other"
25. _has_bar_ - boolean
26. _located_ - string, could be "indoors", "outdoors", "other_location"
27. _dress_code_ - string
28. _has_vr_ - boolean
29. _audio_description_ - string
20. _lighting_description_ - string
31. _stage_description_ - string
32. _emails_ - array of objects, each object has two fields:
_name_ - string;
_email_ - string
33. _office_hours_ - array of objects, each object has 3 fields:
_begin_time_ - time in format "hh:mm";
_end_time_ - time in format "hh:mm";
_day_ - string, could be "Sunday", "Monday", "Tuesday", ...
34. _operating_hours_ - array of objects, each object has 3 fields:
_begin_time_ - time in format "hh:mm";
_end_time_ - time in format "hh:mm";
_day_ - string, could be "Sunday", "Monday", "Tuesday", ...
35. _dates_ - array of objects, each object has 5 fields:
_begin_date_ - date in format "dd.mm.yyyy";
_end_date_ - date in format "dd.mm.yyy";
_is_available_ - boolean;
_price_ - integer;
_booking_notice_ - string, could be "same_day", "one_day", "two_seven_days"
 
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

## Fields for body of update methods
 
1. _user_name_ - string
2. _display_name_ - string
3. _phone_ - string
4. _image_ - string, base64 of image
5. _about_ - string
6. _genres_ - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... (see full list in Genres route)
7. _price_ - integer
8. _lat_ - float
9. _lng_ - float
10. _address_ - string
12. _video_links_ - array of links to videos
 
 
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
