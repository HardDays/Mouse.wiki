# Register user
## POST https://mouse-back.herokuapp.com/users
## Body:

{

	"email": "kekeke1",

	"password": "abacaba2"

}

## Result body:
{

    "id": 1,

    "email": "kekeke1",

    "created_at": "2017-10-30T17:10:05.318Z",

    "updated_at": "2017-10-30T17:10:05.318Z",

    "google_id": null,

    "twitter_id": null

}
# Authorize
## POST https://mouse-back.herokuapp.com/auth/login
## Body:
{

	"email":"kekeke1",

	"password":"abacaba2"

}
## Result body:
{

    "token": "ae53028b1c16a21f1231aa82088d05daca700ed6cfcc17747bcc6aeba60365c9"

}
# Create venue account
## POST https://mouse-back.herokuapp.com/accounts
## Body:
{

	"account_type": "venue",

	"user_name": "useruser",

	"address": "Donetsk",

	"venue_type": "night_club",

	"located": "indoors",

	"operating_hours": [{
		"day": "Monday",

		"begin_time":"12:00",

		"end_time":"23:00"

	}],

	"office_hours": [{

		"day": "Monday",

		"begin_time":"12:00",

		"end_time":"23:00"

	}],

	"emails": [{

		"name": "sfdfsd",

		"email": "asasa"

	}],

	"dates": [{

		"begin_date": "15.12.2017",

		"end_date": "16.12.2017",

		"is_available": true,

		"booking_notice": "one_day"

	}]

}
## Result body:
{

    "id": 14,

    "address": "Donetsk",

    "lat": null,

    "lng": null,

    "created_at": "2017-10-31T10:22:12.299Z",

    "updated_at": "2017-10-31T10:22:12.369Z",

    "followers_count", 0,

    "following_count": 0,

    "description": null,

    "phone": null,

    "fax": null,

    "bank_name": null,

    "account_bank_number": null,

    "account_bank_routing_number": null,

    "capacity": null,

    "num_of_bathrooms": null,

    "min_age": null,

    "venue_type": "night_club",

    "has_bar": null,

    "located": "indoors",

    "dress_code": null,

    "has_vr": null,

    "audio_description": null,

    "lighting_description": null,

    "stage_description": null,

    "user_name": "useruser",

    "display_name": null,

    "image_id": null,

    "account_type": "venue",

    "operating_hours": [

        {

            "day": 0,

            "begin_time": "2000-01-01T12:00:00.000Z",

            "end_time": "2000-01-01T23:00:00.000Z"

        }

    ],

    "office_hours": [

        {

            "day": 0,

            "begin_time": "2000-01-01T12:00:00.000Z",

            "end_time": "2000-01-01T23:00:00.000Z"

        }

    ],

    "dates": [

        {

            "begin_date": "2017-12-15",

            "end_date": "2017-12-16",

            "is_available": 1,

            "price": null,

            "booking_notice": "one_day"

        }

    ],

    "emails": [

        {

            "name": "sfdfsd",

            "email": "asasa"

        }
    ]

}

# Create fan account
## POST https://mouse-back.herokuapp.com/accounts
## Body:
{

	"account_type": "fan",

	"user_name": "useruser1",

	"genres":["pop", "rock"]

}
## Result body:
{

    "id": 15,

    "bio": null,

    "address": null,

    "lat": null,

    "lng": null,

    "created_at": "2017-10-31T10:24:47.850Z",

    "updated_at": "2017-10-31T10:24:47.905Z",

    "user_name": "useruser1",

    "display_name": null,

    "phone": null,

    "image_id": null,

    "account_type": "fan",

    "genres": [

        {

            "genre": "pop"

        },

        {

            "genre": "rock"

        }

    ]

}

# Get accounts
## GET https://mouse-back.herokuapp.com/accounts?extended=true
## Result body:
[

{

    "id": 14,

    "address": "Donetsk",

    "lat": null,

    "lng": null,

    "created_at": "2017-10-31T10:22:12.299Z",

    "updated_at": "2017-10-31T10:22:12.369Z",

    "followers_count", 0,

    "following_count": 0,

    "description": null,

    "phone": null,

    "fax": null,

    "bank_name": null,

    "account_bank_number": null,

    "account_bank_routing_number": null,

    "capacity": null,

    "num_of_bathrooms": null,

    "min_age": null,

    "venue_type": "night_club",

    "has_bar": null,

    "located": "indoors",

    "dress_code": null,

    "has_vr": null,

    "audio_description": null,

    "lighting_description": null,

    "stage_description": null,

    "user_name": "useruser",

    "display_name": null,

    "image_id": null,

    "account_type": "venue",

    "operating_hours": [

        {

            "day": 0,

            "begin_time": "2000-01-01T12:00:00.000Z",

            "end_time": "2000-01-01T23:00:00.000Z"

        }

    ],

    "office_hours": [

        {

            "day": 0,

            "begin_time": "2000-01-01T12:00:00.000Z",

            "end_time": "2000-01-01T23:00:00.000Z"

        }

    ],

    "dates": [

        {

            "begin_date": "2017-12-15",

            "end_date": "2017-12-16",

            "is_available": 1,

            "price": null,

            "booking_notice": "one_day"

        }

    ],

    "emails": [

        {

            "name": "sfdfsd",

            "email": "asasa"

        }
    ]

},

{

    "id": 15,

    "bio": null,

    "address": null,

    "lat": null,

    "lng": null,

    "created_at": "2017-10-31T10:24:47.850Z",

    "updated_at": "2017-10-31T10:24:47.905Z",

    "followers_count", 0,

    "following_count": 0,

    "user_name": "useruser1",

    "display_name": null,

    "phone": null,

    "image_id": null,

    "account_type": "fan",

    "genres": [

        {

            "genre": "pop"

        },


        {

            "genre": "rock"

        }

    ]

}

]

