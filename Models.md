# User 

## Description

Model describes user parameters for login and list of accounts

## Fields for body of create methods

1. email - string, not empty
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

1. user_name - string, not empty, begins with "@"
2. display_name - string, optional
3. phone - string, optional
4. account_type - string, equals to "fan"
5. bio - string, optional
6. address - string, optional, should be address or lat with lng only, or nothing
7. lat - float, optional, should be address or lat with lng only, or nothing
8. lng - float, optional, should be address or lat with lng only, or nothing
9. image - string, optional, should contain base64 of image

## Fields for body of update methods

1. user_name - string, optional, begins with "@"
2. display_name - string, optional
3. phone - string, optional
4. bio - string, optional
5. address - string, optional, should be address or lat with lng only, or nothing
6. lat - float, optional, should be address or lat with lng only, or nothing
7. lng - float, optional, should be address or lat with lng only, or nothing
8. image - string, optional, should contain base64 of image

## Fields retrieved by get methods

1. id - integer
2. user_name - string
3. display_name - string
4. phone - string
5. bio - string
6. address - string
7. lat - float
8. lng - float
9. image_id - integer
10. account_type - string, equals to "fan"
11. created_at - timestamp
12. updated_at - timestamp








