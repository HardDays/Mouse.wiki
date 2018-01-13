All models are JSON objects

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

Example: if user input email that already used and short password, the body will be:

{

   "email": ["ALREADY_TAKEN"],

   "password": ["TOO_SHORT"]

}

# Event

## Description

Model contains event

## Fields retrieved by get methods

Base fields:

1. _id_ - integer
2. _name_ - string
3. _tagline_ - string 
4. _description_ - string 
5. _created_at_ - timestamp
6. _updated_at_ - timestamp
7. _funding_from_ - timestamp
8. _funding_to_ - timestamp
9. _funding_goal_ - string
10. _date_ - timestamp
11. _backers_ - array of integers
12. _founded_ - integer, total price

Extended fields:

13. _collaborators_ - array of accounts
14. _genres_ - array of strings
15. _artist_ - artist model
16. _venue_ - venue model
17. _tickets_ - array of json object with _name_ and _type_ of ticket

Analytics fields:

13. _location_ - string
14. _likes_ - integer

# Ticket

## Description

Model contains ticket

## Fields retrieved by get methods

1. _id_ - integer
2. _name_ - string
3. _price_ - integer
4. _count_ - integer
5. _created_at_ - timestamp
6. _updated_at_ - timestamp
7. _is_special_ - boolean
8. _event_id_ - integer
9. _type_ - string
10. _category_ - string

# Token

## Description

Used for authorize users, passed in "Authorization" in request

## Fields returned after authorization
1. _token_ - string, not empty

# Image

## Description

Image object 

## Fields for create methods
1. _image_ - string, not empty, base64 of image

## Fields for get methods

1. _id_ - integer, id of image
2. _base64_ - string, base64 of image
3. _created_at_ - timestamp
4. _updated_at_ - timestamp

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
5. _created_at_ - timestamp
6. _updated_at_ - timestamp
7. _is_phone_validated_ - boolean
8. _register_phone_ - string
9. _token_ - string, return only after creation

# Fan account

## Description

Model describes fan account 

## Fields for body of create methods

1. _user_name_ - string
2. _display_name_ - string
3. _phone_ - string
4. _image_ - string, base64 of image
5. _account_type_ - string, equals to "fan"
6. _bio_ - string
7. _address_ - string
8. _lat_ - float
9. _lng_ - float
10. _genres_ - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... to be done 

## Fields for body of update methods

1. _user_name_ - string
2. _display_name_ - string
3. _phone_ - string
4. _image_ - string, base64 of image
5. _bio_ - string
6. _address_ - string
7. _lat_ - float
8. _lng_ - float
9. _genres_ - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... to be done 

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

Extended fields:

9. _bio_ - string
10. _address_ - string
11. _lat_ - float
12. _lng_ - float
13. _genres_ - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... to be done 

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

6. _address_ - string
7. _lat_ - float
8. _lng_ - float
9. _description_ - string
10. _phone_ - string
11. _fax_ - string
12. _bank_name_ - string
13. _account_bank_number_ - string
14. _account_bank_routing_number_ - string
15. _capacity_ - integer
16. _num_of_bathrooms_ - integer
17. _min_age_ - integer
18. _venue_type_ - string,could be "night_club", "concert_hall", "event_space", "theatre", "additional_room", "stadium_arena", "outdoor_space", "private_residence", "other"
19. _has_bar_ - boolean
20. _located_ - string, could be "indoors", "outdoors", "other_location"
21. _dress_code_ - string
22. _has_vr_ - boolean
23. _audio_description_ - string
24. _lighting_description_ - string
25. _stage_description_ - string
26. _emails_ - array of objects, each object has two fields: 
_name_ - string;
_email_ - string
27. _office_hours_ - array of objects, each object has 3 fields: 
_begin_time_ - time in format "hh:mm";
_end_time_ - time in format "hh:mm";
_day_ - string, could be "Sunday", "Monday", "Tuesday", ...
28. _operating_hours_ - array of objects, each object has 3 fields: 
_begin_time_ - time in format "hh:mm";
_end_time_ - time in format "hh:mm";
_day_ - string, could be "Sunday", "Monday", "Tuesday", ...
29. _dates_ - array of objects, each object has 5 fields: 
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
7. _genres_ - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... to be done 

## Fields for body of update methods

1. _user_name_ - string
2. _display_name_ - string
3. _phone_ - string
4. _image_ - string, base64 of image
5. _about_ - string
6. _genres_ - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... to be done 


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

Extended fields:

9. _about_ - string
10. _genres_ - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... to be done 



