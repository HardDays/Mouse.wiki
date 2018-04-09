# Table of contents:
* [Home](https://github.com/HardDays/Mouse/wiki)
* [Errors](https://github.com/HardDays/Mouse/wiki/Errors)
* [Phone Validation](https://github.com/HardDays/Mouse/wiki/Phone-Validation)
* [User and Token](https://github.com/HardDays/Mouse/wiki/User-and-Token)
* [Artist account](https://github.com/HardDays/Mouse/wiki/Artis-account)
* [Fan account](https://github.com/HardDays/Mouse/wiki/Fan-account)
* [Venue account](#venue-account)
    * [Description](#description-1)
    * [Fields for body of create methods](#fields-for-body-of-create-methods-1)
    * [Fields for body of update methods](#fields-for-body-of-update-methods-1)
    * [Fields retrieved by get methods](#fields-retrieved-by-get-methods-1)
* [Image](https://github.com/HardDays/Mouse/wiki/Image)
* [Genre](https://github.com/HardDays/Mouse/wiki/Genre)
* [Events](https://github.com/HardDays/Mouse/wiki/Events)
* [Comment](https://github.com/HardDays/Mouse/wiki/Comment)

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
11. _capacity_ - integer, optional, should be greater than zero
12. _has_vr_ - boolean, optional
13. _venue_type_ - string, optional, could be "private_residence", "public_venue"
14. _venue_video_links_ - array of links to videos
15. _genres_ - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... (see full list in Genres route)
16. _ve_capacity_ - integer

### Fields for public venue only
17. _fax_ - string, optional
18. _bank_name_ - string, optional
19. _account_bank_number_ - string, optional
20. _account_bank_routing_number_ - string, optional
21. _num_of_bathrooms_ - integer, optional, should be greater or equal to zero
22. _min_age_ - integer, optional, should be greater than zero
23. _has_bar_ - boolean, optional
24. _located_ - string, optional, could be "indoors", "outdoors", "other_location"
25. _type_of_sace_ - string, optional, could be "night_club", "concert_hall", "event_space", "theatre", "additional_room", "stadium_arena", "outdoor_space", "other"
26. _price_ - integer, optional (needed for search)
27. _dress_code_ - string, optional
28. _audio_description_ - string, optional
29. _lighting_description_ - string, optional
30. _stage_description_ - string, optional
31. _emails_ - array of objects, each object has two fields:
_name_ - string, optional
_email_ - string, optional
32. _office_hours_ - array of objects, each object has 3 fields:
_begin_time_ - time in format "hh:mm", optional
_end_time_ - time in format "hh:mm", optional
_day_ - string, could be "Sunday", "Monday", "Tuesday", ...
33. _operating_hours_ - array of objects, each object has 3 fields:
_begin_time_ - time in format "hh:mm", optional
_end_time_ - time in format "hh:mm", optional
_day_ - string, could be "Sunday", "Monday", "Tuesday", ...
34. _dates_ - array of objects, each object has 5 fields:
_begin_date_ - date in format "dd.mm.yyyy", optional
_end_date_ - date in format "dd.mm.yyy", optional
_is_available_ - boolean, optional
_price_ - integer, optional
_booking_notice_ - string, could be "same_day", "one_day", "two_seven_days"
 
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
 
Extended fields:

11. _video_links_ - array of links to videos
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
32. _ve_capacity_ - integer
33. _emails_ - array of objects, each object has two fields:
_name_ - string;
_email_ - string
34. _office_hours_ - array of objects, each object has 3 fields:
_begin_time_ - time in format "hh:mm";
_end_time_ - time in format "hh:mm";
_day_ - string, could be "Sunday", "Monday", "Tuesday", ...
35. _operating_hours_ - array of objects, each object has 3 fields:
_begin_time_ - time in format "hh:mm";
_end_time_ - time in format "hh:mm";
_day_ - string, could be "Sunday", "Monday", "Tuesday", ...
36. _dates_ - array of objects, each object has 5 fields:
_begin_date_ - date in format "dd.mm.yyyy";
_end_date_ - date in format "dd.mm.yyy";
_is_available_ - boolean;
_price_ - integer;
_booking_notice_ - string, could be "same_day", "one_day", "two_seven_days"
37. _genres_ - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... (see full list in Genres route)
38. _price_ - integer

