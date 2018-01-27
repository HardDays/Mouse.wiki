# Table of contents:
* [Home](https://gist.github.com/av0kado/468d8826b4893dc757a0a02571b8b4ef)
* [Errors](https://gist.github.com/av0kado/69410d94e44ec7e9195faeb40a457af9)
* [Phone Validation](https://gist.github.com/av0kado/d80ea0430095e9ffb06fc11050e77d46)
* [User and Token](https://gist.github.com/av0kado/5cf1d1a6714b187df561840e194aed5d)
* [Accounts](https://gist.github.com/av0kado/e40013f0895d0b7b1b36ca0f1f526a23)
* [Image](https://gist.github.com/av0kado/99bb5ede25920655aa300ef6be946dd2)
* [Genre](https://gist.github.com/av0kado/9c4aa2bd8ccf017a87a1aaa2f964940f)
* [Events](https://gist.github.com/av0kado/9c6425adc5a0771efc05e0eb8b586297)
  * [Event](#event)
    * [Description](#description)
    * [Fields retrieved by create and list methods](#fields-retrieved-by-create-and-list-methods)
  * [Ticket](#ticket)
    * [Description](#description-1)
    * [Fields retrieved by get methods](#fields-retrieved-by-get-methods)
* [Comment](https://gist.github.com/av0kado/ba49bfcc5db61646bc3ba54365f578b5)
  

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
15. _date_ - timestamp
16. _backers_ - array of integers
17. _funded_ - integer, total price
 
Extended fields (retrieved by id):
 
18. _collaborators_ - array of accounts
19. _genres_ - array of strings
20. _artist_ - artist model
21. _venue_ - venue model
22. _tickets_ - array of json object with _id_, _name_ and _type_ and _category_ of ticket
 
Analytics fields:
 
23. _location_ - string
24. _likes_ - integer
25. _comments_ - integer
 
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