## Register

`POST 'api/user/create/'`

* Author: Ege Can Kaya

* Definition: Allows a user to register

* Example Response Value:
    ```javascript
    {
        "email": "egekaya@somemail.com",
        "username": "egekaya"
    }
    ```
* Example Failure Value:
    ```javascript
    {
        "username": [
            "This field is required."
        ],
        "password": [
            "This field is required."
        ]
    }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | username | Username of registering user | Body | String |
    | email | Email address of registering user | Body | String |
    | password | Password of registering user | Body | String |


* Response Messages
  * 201: Created.
  * 400: Bad request.

## Login (obtain JWT token)

`POST 'api/token/obtain/'`

* Author: Ege Can Kaya

* Definition: Takes a set of user credentials and returns an access and refresh JSON web token pair to prove the authentication of those credentials.

* Example Response Value:
    ```javascript
    {
        "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTYzODAzMzQ0OCwiaWF0IjoxNjM2ODIzODQ4LCJqdGkiOiJiNDkxZjIwZjU2OTY0YTJiYjI2OTIyNWJjMmZkNTc3YSIsInVzZXJfaWQiOjR9.tCGeBNzTXXBA8fTC2eqxyy2wfa1tYEN8nL0mSCzftP0",
        "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjM2ODI0MTQ4LCJpYXQiOjE2MzY4MjM4NDgsImp0aSI6ImY0ZWIyNDY5ZWIwZDQyMDQ4NzI1NTAyNDQ5YjZlYTM2IiwidXNlcl9pZCI6NH0.HgN9BIi3F-1lnio_s32IHdsHNDUlAuNcWaE_s9A11vY"
    }
    ```
* Example Failure Value:
    ```javascript
    {
        "detail": "No active account found with the given credentials"
    }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | username | Username | Body | String |
    | password | Password | Body | String |


* Response Messages
  * 200: OK.
  * 401: Unauthorized.

## Login (refresh JWT token)

`POST 'api/token/refresh/'`

* Author: Ege Can Kaya

* Definition: Takes a refresh type JSON web token and returns an access type JSON web token if the refresh token is valid.

* Example Response Value:
    ```javascript
    {
        "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjM2ODI0NDUxLCJpYXQiOjE2MzY4MjM4NDgsImp0aSI6IjY3ZTRlZDE2NzQyYTQyYTZiOGY2OTBiZTFmMTUzZjQ1IiwidXNlcl9pZCI6NH0.J9WhNq04miuDSABsobZtPHS5drcXxcq0eQE6MH44-zU",
        "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTYzODAzMzc1MSwiaWF0IjoxNjM2ODI0MTUxLCJqdGkiOiI0NjQ0MDFjNGY2ZjA0OTA3YjZlZTA3NDA0ZmQ0ZmI0MiIsInVzZXJfaWQiOjR9.r4q3jpcilwT6bqXupFqhSnu7pc58IzPNJXilnfwhwwM"
    }
    ```
* Example Failure Value:
    ```javascript
    {
        "detail": "Token is invalid or expired",
        "code": "token_not_valid"
    }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | Refresh | Refresh type JWT token | Body | String |


* Response Messages
  * 200: OK.
  * 401: Unauthorized.

## Reset password (send mail)

`POST 'api/password/reset/'`

* Author: Ege Can Kaya

* Definition: Provides a method to request a password reset token based on an e-mail address

* Example Response Value:
    ```javascript
    {
        "status": "OK"
    }
    ```
* Example Failure Value:
    ```javascript
    {
        "email": [
        "We couldn't find an account associated with that email. Please try a different e-mail address."
        ]
    }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | Email | Email address of user trying to reset their password | Body | String |


* Response Messages
  * 200: OK.
  * 400: Bad request.

## Reset password (confirmation)

`POST 'api/password/reset/confirm/'`

* Author: Ege Can Kaya

* Definition: Provides a method to reset a password based on a unique token

* Example Response Value:
    ```javascript
    {
        "status": "OK"
    }
    ```
* Example Failure Value:
    ```javascript
    {
        "detail": "Not found."
    }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | Password | New password for the user | Body | String |
    | Token | Token received by email by the user allowing them to choose a new password | Body | String |


* Response Messages
  * 200: OK.
  * 400: Bad request.
  * 404: Not found.



## Get event by id

`GET 'eventposts/<id of event>'`

* Author: İbrahim Kağan Bayat

* Definition: Allows a user to fetch an event from database

* Example Response Value:
    ```javascript
   {
    "id": 2,
    "content": "Event123",
    "title": "Event123",
    "creation_date": "2021-11-01T19:05:38Z",
    "location": "EventLoc",
    "date": "2021-11-01T19:06:17Z",
    "duration": "19:06:33",
    "sport": "sport",
    "age_group": 8,
    "player_capacity": 5,
    "spec_capacity": 4,
    "players": 7,
    "spectators": 6,
    "latitude": 6.0,
    "longitude": 5.0,
    "owner": 1 }
    ```



* Example Failure Value:
    ```javascript
    {
      It gives 204 error code (No content).
    }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | id| ID of the searched event | Path| Int|
    | content|  Content of the searched event | Body | String |
    | title| Title of the searched event| Body | String |
    | creation_date| Creation date of the searched event | Body | DateTime |
    | location| Location of the searched event | Body | String |
    | date| Date of the searched event | Body | DateTime |
    | duration| Duration of the searched event | Body | DateTime |
    | sport| Sport type of the searched event | Body | Char |
    | age_group| Which age group is preferred for the  searched event | Body | Integer|
    | player_capacity| Player capacity of the searched event | Body | Integer|
    | spec_capacity| Spectator capacity of the searched event | Body | Integer |
    | players| Players of the searched event | Body | Integer|
    | spectators| Spectators of the searched event | Body | Integer |
    | latitude| Latitude of the searched event | Body | Float |
    | longitude| Longitude of the searched event | Body | Float |
    | owner| Owner of the searched event | Body | User |



* Response Messages
  * 200: Ok.
  * 204: No Content.





## Get all events 

`GET 'eventposts/all'`

* Author: İbrahim Kağan Bayat

* Definition: Allows a user to fetch all event from database



* Example Response Value:
    ```javascript
   [
    {
        "id": 1,
        "content": "Event",
        "title": "Event1",
        "creation_date": "2021-11-01T19:05:38Z",
        "location": "EventLoc",
        "date": "2021-11-01T19:06:17Z",
        "duration": "19:06:33",
        "sport": "sport",
        "age_group": 8,
        "player_capacity": 5,
        "spec_capacity": 4,
        "players": 7,
        "spectators": 6,
        "latitude": 6.0,
        "longitude": 5.0,
        "owner": 1
    },
    {
        "id": 2,
        "content": "Event123",
        "title": "Event123",
        "creation_date": "2021-11-01T19:05:38Z",
        "location": "EventLoc",
        "date": "2021-11-01T19:06:17Z",
        "duration": "19:06:33",
        "sport": "sport",
        "age_group": 8,
        "player_capacity": 5,
        "spec_capacity": 4,
        "players": 7,
        "spectators": 6,
        "latitude": 6.0,
        "longitude": 5.0,
        "owner": 1
   }]
   ```


* Example Failure Value:
    ```javascript
    {
      It gives 204 error code (No content).
    }
    ```


* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | id| ID of the searched event | Path| Int|
    | content|  Content of the searched event | Body | String |
    | title| Title of the searched event| Body | String |
    | creation_date| Creation date of the searched event | Body | DateTime |
    | location| Location of the searched event | Body | String |
    | date| Date of the searched event | Body | DateTime |
    | duration| Duration of the searched event | Body | DateTime |
    | sport| Sport type of the searched event | Body | Char |
    | age_group| Which age group is preferred for the  searched event | Body | Integer|
    | player_capacity| Player capacity of the searched event | Body | Integer|
    | spec_capacity| Spectator capacity of the searched event | Body | Integer |
    | players| Players of the searched event | Body | Integer|
    | spectators| Spectators of the searched event | Body | Integer |
    | latitude| Latitude of the searched event | Body | Float |
    | longitude| Longitude of the searched event | Body | Float |
    | owner| Owner of the searched event | Body | User |



* Response Messages
  * 200: Ok.
  * 204: No Content.


## Create an event 

`POST 'eventposts/'`

* Author: İbrahim Kağan Bayat

* Definition: Allows a user to create an event

* Example Response Value:
    ```javascript
   [
    {
        "id": 1,
        "content": "Event",
        "title": "Event1",
        "creation_date": "2021-11-01T19:05:38Z",
        "location": "EventLoc",
        "date": "2021-11-01T19:06:17Z",
        "duration": "19:06:33",
        "sport": "sport",
        "age_group": 8,
        "player_capacity": 5,
        "spec_capacity": 4,
        "players": 7,
        "spectators": 6,
        "latitude": 6.0,
        "longitude": 5.0,
        "owner": 1
    },
    {
        "id": 2,
        "content": "Event123",
        "title": "Event123",
        "creation_date": "2021-11-01T19:05:38Z",
        "location": "EventLoc",
        "date": "2021-11-01T19:06:17Z",
        "duration": "19:06:33",
        "sport": "sport",
        "age_group": 8,
        "player_capacity": 5,
        "spec_capacity": 4,
        "players": 7,
        "spectators": 6,
        "latitude": 6.0,
        "longitude": 5.0,
        "owner": 1
    }]
   ```


* Example Failure Value:
    ```javascript
    {
      It gives 204 error code (No content).
    }
    ```


* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | id| ID of the searched event | Body| Int|
    | content|  Content of the searched event | Body | String |
    | title| Title of the searched event| Body | String |
    | creation_date| Creation date of the searched event | Body | DateTime |
    | location| Location of the searched event | Body | String |
    | date| Date of the searched event | Body | DateTime |
    | duration| Duration of the searched event | Body | DateTime |
    | sport| Sport type of the searched event | Body | Char |
    | age_group| Which age group is preferred for the  searched event | Body | Integer|
    | player_capacity| Player capacity of the searched event | Body | Integer|
    | spec_capacity| Spectator capacity of the searched event | Body | Integer |
    | players| Players of the searched event | Body | Integer|
    | spectators| Spectators of the searched event | Body | Integer |
    | latitude| Latitude of the searched event | Body | Float |
    | longitude| Longitude of the searched event | Body | Float |
    | owner| Owner of the searched event | Body | User |



* Response Messages
  * 201: Created.
  * 400: Bad request.


## View profile

`GET 'api/users/<username>/'`

* Author: Ege Can Kaya

* Definition: Views the profile of a user

* Example Response Value:
    ```javascript
    {
        "first_name": "Ege",
        "last_name": "Kaya",
        "bio": "Hello, I love sports.",
        "fav_sport_1": "football",
        "fav_sport_2": "basketball",
        "fav_sport_3": "tennis",
        "location": "Istanbul"
    }
    ```
* Example Failure Value:
    ```javascript

    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | username | Username of profile to view | Path | String |


* Response Messages
  * 200: OK.
  * 204: No content.



