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
8. _lat_ - float (MUST be filled for search)
9. _lng_ - float (MUST be filled for search)
10. _preferred_address_ - string
11. _artist_video_links_ - array of video links objects: [{'name': '', 'album_name': '', 'link': ''}, {...}]
12. _first_name_ - string
13. _last_name- - string
14. _stage_name_ - string
15. _manager_name_ - string
16. _audio_links_ - array of links to audio objects: [{'song_name': '', 'album_name': '', 'audio_link': ''}, {...}]
17. _artist_albums_ - array of album objects: [{'album_name': '', 'album_artwork': '', 'album_link': ''}, {...}]
18. _available_dates_ - array of available dates objects [{'begin_date': '', 'end_date': '', {...}]
19. _performance_min_time_ - integer
20. _performance_max_time_ - integer
21. _price_from_ - integer
22. _price_to_ - integer
23. _additional_hours_price_ - integer
24. _is_hide_pricing_from_profile_ - boolean
25. _is_hide_pricing_from_search_ - boolean
26. _days_to_travel_ - integer
27. _is_perform_with_band_ - boolean
28. _can_perform_without_band_ - boolean
29. _is_perform_with_backing_vocals_ - boolean
30. _can_perform_without_backing_vocals_ - boolean
31. _is_permitted_to_stream_ - boolean
32. _is_permitted_to_advertisement_ - boolean
33. _has_conflict_contracts_ - boolean
34. _conflict_companies_names_ - string
35. _preferred_venue_text_ - string
36. _min_time_to_book_ - integer
37. _min_time_to_free_cancel_ - integer
38. _late_cancellation_fee_ - integer
39. _refund_policy_ - string
40. _artist_riders_ - array of rider objects: [{'rider_type': 'stage|backstage|hospitality|technical', 'uploaded_file': '', 'description': '', 'is_flexible': ''}, {...}]"
41. _preferred_venues_, - array of preferred venue type
42. _facebook_ - string
43. _twitter_ - string
44. _instagram_ - string
45. _snapchat_ - string
46. _spotify_ - string
47. _soundcloud_ - string
48. _youtube_ - string
 
 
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

11. _videos_ - array of links to videos 
12. _about_ - string
13. _genres_ - array of strings, each string could be: "rock", "pop", "jazz", "rap", ... (see full list in Genres route)
14. _lat_ - float (MUST be filled for search)
15. _lng_ - float (MUST be filled for search)
16. _preferred_address_ - string
17. _first_name_ - string
18. _last_name- - string
19. _stage_name_ - string
20. _manager_name_ - string
21. _audio_links_ - array of links to audio objects: [{'song_name': '', 'album_name': '', 'audio_link': ''}, {...}]
22. _artist_albums_ - array of album objects: [{'album_name': '', 'album_artwork': '', 'album_link': ''}, {...}]
23. _available_dates_ - array of available dates objects [{'begin_date': '', 'end_date': '', {...}]
24. _performance_min_time_ - integer
25. _performance_max_time_ - integer
26. _price_from_ - integer
27. _price_to_ - integer
28. _additional_hours_price_ - integer
29. _is_hide_pricing_from_profile_ - boolean
30. _is_hide_pricing_from_search_ - boolean
31. _days_to_travel_ - integer
32. _is_perform_with_band_ - boolean
33. _can_perform_without_band_ - boolean
34. _is_perform_with_backing_vocals_ - boolean
35. _can_perform_without_backing_vocals_ - boolean
36. _is_permitted_to_stream_ - boolean
37. _is_permitted_to_advertisement_ - boolean
38. _has_conflict_contracts_ - boolean
39. _conflict_companies_names_ - string
40. _preferred_venue_text_ - string
41. _min_time_to_book_ - integer
42. _min_time_to_free_cancel_ - integer
43. _late_cancellation_fee_ - integer
44. _refund_policy_ - string
45. _artist_riders_ - array of rider objects: [{'rider_type': 'stage|backstage|hospitality|technical', 'uploaded_file': '', 'description': '', 'is_flexible': ''}, {...}]"
46. _preferred_venues_, - array of preferred venue type
47. _facebook_ - string
48. _twitter_ - string
49. _instagram_ - string
50. _snapchat_ - string
51. _spotify_ - string
52. _soundcloud_ - string
53. _youtube_ - string