# User 

## Description

Model describes user parameters for login and list of accounts

## Fields for body of create methods

1. __email__ - string, not empty
2. password - string, not empty
3. password_confirmation - string, optional

## Fields for body of update methods

1. email - string, optional
2. password - string, optional
3. password_confirmation - string, optional
4. old_password - string, need only if you need to change user's password

## Fields retrieved by get methods

1. id - integer
2. email - string
3. google_id - string (could be deleted soon)
4. twitter_id - string (could be deleted soon)
5. created_at - timestamp
6. updated_at - timestamp

# Fan account

## Description

Model describes fan account 

## Fields for body of create methods

1. user_name - string
2. display_name - string
3. phone - string
4. image - string, base64 of image
5. account_type - string, equals to "fan"
6. bio - string
7. address - string
8. lat - float
9. lng - float
10. genres - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... to be done 

## Fields for body of update methods

1. user_name - string
2. display_name - string
3. phone - string
4. image - string, base64 of image
5. bio - string
6. address - string
7. lat - float
8. lng - float
9. genres - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... to be done 

## Fields retrieved by get methods

Base fields:

1. id - integer
2. user_name - string
3. display_name - string
4. phone - string
5. image_id - integer
6. account_type - string, equals to "fan"
7. created_at - timestamp
8. updated_at - timestamp

Extended fields:

9. bio - string
10. address - string
11. lat - float
12. lng - float
13. genres - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... to be done 

# Venue account

## Description

Model describes venue account

## Fields for body of create methods

1. user_name - string
2. display_name - string
3. phone - string
4. image - string, base64 of image
5. account_type - string, equals to "venue"
6. address - string, optional, should be address or lat with lng only, or nothing
7. lat - float, optional, should be address or lat with lng only, or nothing
8. lng - float, optional, should be address or lat with lng only, or nothing
9. description - string, optional
10. phone - string, optional
11. fax - string, optional
12. bank_name - string, optional
13. account_bank_number - string, optional
14. account_bank_routing_number - string, optional
15. capacity - integer, optional, should be greater than zero
16. num_of_bathrooms - integer, optional, should be greater or equal to zero
17. min_age - integer, optional, should be greater than zero
18. venue_type - string, optional, could be "night_club", "concert_hall", "event_space", "theatre", "additional_room", "stadium_arena", "outdoor_space", "private_residence", "other"
19. has_bar - boolean, optional
20. located - string, optional, could be "indoors", "outdoors", "other_location"
21. dress_code - string, optional
22. has_vr - boolean, optional
23. audio_description - string, optional
24. __lighting_description - string, optional
25. __stage_description - string, optional
26. __emails - array of objects, each object has two fields: __name - string, optional and __email - string, optional

## Fields for body of update methods

1. user_name - string, optional, begins with "@"
2. display_name - string, optional
3. phone - string, optional
4. bio - string, optional
5. address - string, optional, should be address or lat with lng only, or nothing
6. lat - float, optional, should be address or lat with lng only, or nothing
7. lng - float, optional, should be address or lat with lng only, or nothing
8. image - string, optional, should contain base64 of image
9. genres - array of strings, optional, each string could be: "rock", "pop", "jazz", "rap", ... to be done 

## Fields retrieved by get methods

Base fields:

1. id - integer
2. user_name - string
3. display_name - string
4. phone - string
5. image_id - integer
6. account_type - string, equals to "fan"
7. created_at - timestamp
8. updated_at - timestamp

Extended fields:

9. bio - string
10. address - string
11. lat - float
12. lng - float
13. genres - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... to be done 





