# Table of contents:
* [Home](https://github.com/HardDays/Mouse/wiki)
* [Errors](https://github.com/HardDays/Mouse/wiki/Errors)
* [Phone Validation](https://github.com/HardDays/Mouse/wiki/Phone-Validation)
* [User and Token](https://github.com/HardDays/Mouse/wiki/User-and-Token)
* [Artist account](https://github.com/HardDays/Mouse/wiki/Artist-account)
* [Fan account](https://github.com/HardDays/Mouse/wiki/Fan-account)
* [Venue account](https://github.com/HardDays/Mouse/wiki/Venue-account)
* [Image](https://github.com/HardDays/Mouse/wiki/Image)
* [Genre](https://github.com/HardDays/Mouse/wiki/Genre)
* [Events](https://github.com/HardDays/Mouse/wiki/Events)
  * [Event](#event)
    * [Description](#description)
    * [Fields retrieved by create and list methods](#fields-retrieved-by-create-and-list-methods)
  * [Ticket](#ticket)
    * [Description](#description-1)
    * [Fields retrieved by get methods](#fields-retrieved-by-get-methods)
* [Comment](https://github.com/HardDays/Mouse/wiki/Comment)
  

# Event
 
## Description
 
Model contains event
 
## Fields retrieved by create and list methods
 
Base fields:
 
1. _id_ - integer
2. _name_ - string
3. _tagline_ - string
4. _description_ - string
5. _created_at_ - timestamp
6. _updated_at_ - timestamp
7. _funding_from_ - timestamp
8. _funding_to_ - timestamp
9. _funding_goal_ - integer
10. _creator_id_ - integer
11. _views_ - integer
12. _clicks_ - integer
13. _has_vr_ - boolean
14. _has_in_person_ - boolean
15. _date_from_ - timestamp
16. _date_to_ - timestamp
17. _event_month_ - string from enum [:jan, :feb, :mar, :apr, :may, :jun, :jul, :aug, :sep, :oct, :nov, :dec]
18. _event_year_ - integer
19. _event_length - integer (in hours)
20. _event_time_ - string from enum [:morning, :afternoon, :evening]
21. _crowdfunding_event_ - boolean
22. _city_lat_ - float
23. _city_lng_ - float
24. _artists_number_ - integer
25. _comments_available_ - boolean 
26. _updates_available_ - boolean
27. _backers_ - integer
28. _funded_ - integer, total price
 
Extended fields (retrieved by id):
 
29. _collaborators_ - array of accounts
30. _genres_ - array of strings
31. _artist_ - array of artist_event models (_artist_id_, _status_, _reason_)
32. _venue_ - array of venue_event models (_venue_id_, _status_, _rental_from_, _rental_to_, _reason_)
33. _tickets_ - array of json object with _id_, _name_ and _type_ and _category_ of ticket
 
Analytics fields:
 
34. _location_ - string
35. _likes_ - integer
36. _comments_ - integer

# Ticket
 
## Description
 
Model contains ticket
 
## Fields retrieved by get methods
 
1. _id_ - integer
2. _name_ - string
3. _description_ - string
4. _price_ - integer
5. _count_ - integer
6. _created_at_ - timestamp
7. _updated_at_ - timestamp
8. _is_special_ - boolean
9. _event_id_ - integer
10. _type_ - string
11. _category_ - string

# Ticket
 
## Description
 
Model contains event updates
 
## Fields retrieved by get methods
 
1. _id_ - null
2. _action_ - "add smth" | "update"
3. _field_ - null | name of the updated field 
4. _created_at_ - timestamp
5. _type_ - type of the model "event" | "artist" | "venue"
