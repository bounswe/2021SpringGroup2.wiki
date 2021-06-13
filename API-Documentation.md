
This page contains list of pages and API documentation of our practice-app 
in CMPE352. We built an API named practice-app and we build also a web application that uses functions of the API. Both frontend and the RESTful API are served on the Amazon Web Services. 

It can be accessed on [http://3.19.67.188](http://3.19.67.188).

Path for the API is http://3.19.67.188/api/v1.0/


# Table Of Contents
* [Pages in Frontend](#Pages-in-Frontend)
    * [Events](#Events)
    * [Event Page](#Event-Page)
    * [Create Event Page](#Create-Event-Page)
    * [Equipments](#Equipments)
    * [Equipment Page](#Equipment-Page)
    * [Notification Page](#Notification-Page)
    * [Users Page](#Users-Page)
* [User API](#User)
    * [Get User](#Get-User)
    * [Get User by ID](#Get-User-by-ID)
    * [Post User](#Post-User)
* [Event API](#Event)
    * [Get Events](#Get-Events)
    * [Get Event by ID](#Get-Event-by-ID)
    * [Post Event](#Post-Event)
    * [Get Weather](#Get-Weather)
    * [Get Sport Types](#Get-Sport-Types)
    * [Get Players](#Get-Players)
* [Spectator API](#Spectator)
    * [Post Spectator](#Post-Spectator)
    * [Get Spectator](#Get-Spectator)
* [Player API](#Player)
    * [Apply As Player](#Apply-As-Player)
    * [Get Players by ID](#Get-Players-by-ID)
* [Comment API](#Comment)
    * [Get Comments](#Get-Comments)
    * [Post Comment](#Post-Comment)
    * [Get Comment by ID](#Get-Comment-By-ID)
* [Answer API](#Answer)
    * [Get Answers](#Get-answers)
    * [Post Answer](#post-answer)
* [Equipment API](#Equipment)
    * [Get Equipment by Id](#get-equipment-by-id)
    * [Get Equipment](#Get-Equipment)
    * [Post Equipment](#Post-Equipment)
    * [Search Equipment](#Equipment-Search)
* [Follow API](#Follow)
    * [Get Followers](#Get-Followers)
    * [Follow User](#Follow-User)
* [Block API](#Block)
    * [Post Block](#Post-Block)
    * [Get Blocked Users](#Get-Blocked-Users)
* [Notification API](#Notification)
    * [Post Notification](#post-notification)
    * [Get Notification](#get-notification)


# Pages in Frontend

## Events

`/events`

Definition: This page is for listing event posts. it has a table that each row represents an event.

API Endpoints
* `/api/v1.0/events GET`

## Event Page


`/event/:id`

Definition: This page is for viewing a single event post. It has attributes of an event post such as location, date, covid risk status of that location, weather conditions... It lists users that are players or spectators of the event. It has also a discussion section that shows comments of the post and their answers.

API Endpoints
* `/api/v1.0/events/<int:event_id> GET` 
* `/api/v1.0/events/<int:event_id>/players GET` 
* `/api/v1.0/events/<int:event_id>/spectators GET`
* `/api/v1.0/events/<int:event_id>/comments GET` 
* `/api/v1.0/events/<int:event_id>/comments/<int:comment_id>/answers GET` 
* `/api/v1.0/weather/<string:city>/<int:year>/<int:month>/<int:day> GET` 
* `/api/v1.0/users/<int:user_id> GET` 

## Create Event Page


`/create-event`

Definition: This page is for creating an event post. It has a form that takes necessary input and makes a post ewquest for creating an event.

API Endpoints
* `/api/v1.0/events POST` 

## Equipments


`/equipments`

Definition: This page is for searching and listing equipment posts. It shows a list of equipment posts as a table.

API Endpoints
* `/api/v1.0/search-equipment-type/<string:equipmentType> GET`

## Equipment Page


`/equipment/:id`

Definition: This page is for viewing a single equipment post. Page has attributes of a post and its creator.

API Endpoints
* `/api/v1.0/equipments/<int:equipment_id> GET` 
* `/api/v1.0/users/<int:user_id> GET` 

## Notification Page

`/notifications`

Definition: This page is for viewing all notifications.

API Endpoints
* `/api/v1.0/notifications GET`

## Users Page

`/users`

Definition: This page is for listing users. Users are viewed with their nickname and avatar.

API Endpoints
* `/api/v1.0/users GET` 
* `/api/v1.0/users/<int:userid> GET`


# User
## Get Users

`GET '/api/v1.0/users/'`

* Author: [Mehmet Saraçoğlu](https://github.com/bounswe/2021SpringGroup2/wiki/Mehmet-Sara%C3%A7o%C4%9Flu)

* Definition: It returns all the users. Searches through the database and returns all the answers.

* Example Response Value:
    ```javascript
    [
       {
          "user_id" : 92581736,
          "nickname" = "oduncubaba",
          "first_name" = "keramettin",
          "last_name" = "tosuncuklar",
          "biography" = "Born, living. Not died yet",
          "birth_year" = "1923",
          "avatar" = "image.png",
          "location" = "cave",
          "fav_sport_1" = "football",
          "fav_sport_2" = "soccer",
          "fav_sport_3" = "ayaktopu",
          "badge_1" = "Woodie",
          "badge_2" = "best player eu",
          "badge_3" = "oldest guy in eu",
          "privacy" = Yes,
          "country" = "not known"
       }
    ]
    ```

* Response Messages
  * 200: Search successful.
  * 404: Not found.

## Get User by ID

`GET '/api/v1.0/users/<int:userid>'`

* Author: [Mehmet Saraçoğlu](https://github.com/bounswe/2021SpringGroup2/wiki/Mehmet-Sara%C3%A7o%C4%9Flu)

* Definition: Returns the user according to the given user ID.

* Example Response Value:
    ```javascript
    {
         "user_id" : 92581736
         "nickname" = "oduncubaba"
         "first_name" = "keramettin"
         "last_name" = "tosuncuklar"
         "biography" = "Born, living. Not died yet"
         "birth_year" = "1923"
         "avatar" = "image.png"
         "location" = "cave"
         "fav_sport_1" = "football"
         "fav_sport_2" = "soccer"
         "fav_sport_3" = "ayaktopu"
         "badge_1" = "Woodie"
         "badge_2" = "best player eu"
         "badge_3" = "oldest guy in eu"
         "privacy" = Yes
         "country" = "not known"
    }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | nickname | Nickname of a user | Path | String |

* Response Messages
  * 200: Search successful.
  * 404: Not found.

## Post User

'POST /api/v1.0/users'

* Author: [Şefika Akman](https://github.com/sseff)

* Definition: This method is for addinf a user. It returns the user.

* Example Response Value:
    ```javascript
    {
          "user_id" : 43525335646,
          "nickname" = "headscef",
          "first_name" = "cansu",
          "last_name" = "suyol",
          "biography" = "writer",
          "birth_year" = 1987,
          "avatar" = "soul.png",
          "location" = "Bursa",
          "fav_sport_1" = "football",
          "fav_sport_2" = "soccer",
          "fav_sport_3" = "basketball",
          "badge_1" = "",
          "badge_2" = "",
          "badge_3" = "",
          "privacy" = false
    }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | user_id | id of a user | Body | Biginteger |
    | nickname | nickname of a user | Body | String |
    | first_name | first name of a user | Body | String |
    | last_name | last name of a user | Body | String |
    | biography | biography of a user | Body | String |
    | birth_year | birth year of a user | Body | Integer |
    | avatar | avatar of a user | Body | String |
    | location | location of a user | Body | String |
    | fav_sport_1 | favorite sport 1 of a user | Body | String |
    | fav_sport_2 | favorite sport 2 of a user | Body | String |
    | fav_sport_3 | favorite sport 3 of a user | Body | String |
    | badge_1 | one of the badges of a user | Body | String |
    | badge_2 | one of the badges of a user | Body | String |
    | badge_3 | one of the badges of a user | Body | String |
    | privacy | privacy of a user | Body | Boolean |

* Response Messages
  * 201: Successful.
  * 400: Not found.



# Event
## Get Events
`GET /api/v1.0/events`

* Author: [Berkay Döner](https://github.com/berkaydoner)

* Definition: This method implements a search mechanism for events. It takes several filter parameters and returns the list of events that satisfy these filters. All filters are optional except the location filter, which is used to filter the events that are in the given radius of the given location. Location can be either given as an address string, which is converted into coordinates using Geocoding API of Google or it can be calculated from the IP address of the user, which is converted to coordinates using Geolocation API of Google.
* Example GET Request

```/api/v1.0/events?ip=false&radius=300&empty=true&search=Everyone&ageGroup=20,30&dateBegin=06/06/2021 13:00:00&dateEnd=20/06/2021 15:00:00&skillLevel=Beginner&address=Boğaziçi Üniversitesi&orderby=title&order=desc&sport=Football```
* Example Response Value
    ```javascript
    [
        {
            "content": "People who are looking for a tennis court can apply this event. Our court is for you if you are seeking for a clean and well-lit court.",
            "creationDate": "2021-06-05 13:02:37",
            "eventAgeGroup": "[20, 30]",
            "eventDate": "2021-06-05",
            "eventHours": "13:00:00",
            "eventLatitude": "41.0869173",
            "eventLongitude": "29.0321301",
            "eventPlayerCapacity": "3",
            "eventPlayers": "[1, 2]",
            "eventSkillLevel": "Beginner",
            "eventSpectatorCapacity": "10",
            "eventSpectators": "[1, 2, 3]",
            "eventSport": "Tennis",
            "location": "Etiler Tennis Club",
            "ownerID": "1",
            "postID": "1",
            "title": "Tennis Game for Everyone"
        }
    ]
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | ip | Whether or not use IP address to calculate coordinates. Can be either "true" or "false". | Query | String |
    | address | Address to find events nearby. Not necessary if the ip is "true". | Query | String |
    | radius | Radius to find nearby events, unit is kilometers. Must be given. | Query | Integer |
    | empty | Whether or not show the full events. Full events are not displayed if empty is "true", are displayed if "false" | Query | String |
    | sport | Sport type of searched events. Only the events with the given sport type are displayed. | Query | String |
    | skillLevel | Skill level of the searched events. It is an enumeration of "Beginner", "Preintermediate", "Intermediate", "Advanced" and "Expert". Other values are not accepted. | Query | String |
    | search | Keyword to be searched in the title and description of the events. Only those events that contains the keyword are displayed. | Query | String |
    | ageGroup | A tuple containing the lower and upper bounds of the age group of events. Both bounds are inclusive. Tuple is given without paranthesis, e.g. 20,30 | Query | Integer Tuple |
    | dateBegin | A datetime object with format "%d/%m/%Y %H:%M:%S". Must be given together with dateEnd to filter the events that will take place between two dates. Events are filtered with respect to date and time separately. For example, when 06/06/2021 13:00:00 and 20/06/2021 15:00:00 are given as dateBegin and dateEnd, filtered events will take place in between 13:00:00 and 15:00:00, 07/06/2021 12:00:00 would not be returned for this query, even though its date is between the given dates. | Query | Datetime |
    | dateEnd | A datetime object with format "%d/%m/%Y %H:%M:%S". Must be given together with dateBegin. | Query | Datetime |
Since all parameters are query parameters, they are converted to string when request is sent.
    | orderby | Column name to sort the events. title, content, eventSport, location, eventSkillLevel, eventDate can be used for sorting. | Query | String |
    | order | Direction of the sorting. Must be "asc" or "desc". "asc" results in ascending order and "desc" results in descending order. | Query | String |

* Response Messages
  * 200: Search is successful, list of json objects are returned as above.
  * 404: Address could not be converted into coordinates.

  ```{'error': 'Address was not found.'}```
  * 400: Search parameters are incorrect, due to either missing parameters or type mismatch. Ex:

  ```{'error': 'Date and time must be in format DD/MM/YYYY HH:MM:SS'}```

## Get Event by ID
`GET /api/v1.0/events/<int:event_id>`

* Author: [Kerem Zaman](https://github.com/KeremZaman)

* Definition: It returns all the event information, current number of daily coronavirus cases in the country of event owner and additional warning remarking risk status according to increase in number of daily cases for 3 days in a row.
* Example Response Value
    ```javascript
    {
   "covid_risk_status":false,
   "current_cases":188762,
   "event":{
      "content":"Very funny event",
      "creationDate":"2021-06-13 08:54:32.050785",
      "eventAgeGroup":"[5, 10)",
      "eventDate":"2021-06-13",
      "eventHours":"13:00:00",
      "eventLatitude":"39.95623",
      "eventLongitude":"32.66393",
      "eventPlayerCapacity":"2",
      "eventPlayers":"[]",
      "eventSkillLevel":"Beginner",
      "eventSpectatorCapacity":"5",
      "eventSpectators":"[]",
      "eventSport":"Tennis",
      "location":"Etiler",
      "ownerID":"55",
      "postID":"1",
      "title":"Tennis Game for Everyone"
   }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | event_id | ID of the event of which the details requested | Path | Integer |

* Response Messages
  * 200: Sucessful
  * 404: Requested event not found

## Post Event
`POST /api/v1.0/events`

* Author: [Bengisu Özaydın](https://github.com/supiket)

* Definition: It posts an event with necessary information: title, date, time, type of sport and player capacity, and with optional information: content, age group, spectator capacity, players, spectators, skill level and address as coordinates. 
* Example Response Value
    ```javascript
    {
        "event":{
            "ownerID":"1",
            "postID":"1",
            "content":"Kickbox sparring training",
            "title":"Group kickbox training",
            "creationDate":"2021-05-06 00:00:00",
            "location":"Hisarustu",
            "eventDate":"2022-01-01",
            "eventHours":"02:00:00",
            "eventSport":"Kickbox",
            "eventAgeGroup":"None",
            "eventPlayerCapacity":"10",
            "eventSpectatorCapacity":"5",
            "eventPlayers":"None",
            "eventSpectators":"None",
            "eventSkillLevel":"Intremediate",
   }
    ```

* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | ownerID | ID of the owner of event | Body | Integer |
    | content | ID of the owner of event | Body | String |
    | title | Title of event | Body | String |
    | creationDate | Creation date of event post | Body | DateTime |
    | location | Location of event | Body | String |
    | eventDate | Date of event | Body | Date |
    | eventHours | How many hours the event will take | Body | Time |
    | eventSport | The sport that event is associated with | Body | String |
    | eventAgeGroup | Target age group of event | Body | Integer Tuple |
    | eventPlayerCapacity | Player capacity of event | Body | Integer |
    | eventSpectatorCapacity | Spectator capacity of event | Body | Integer |
    | eventPlayers | List of player users | Body | Array of Integers |
    | eventSpectators | List of spectator users | Body | Array of Integers |
    | eventSkillLevel | Target skill level of event | Body | Enum |
    | eventLatitude | Latitude of event location coordinates | Body | Float |
    | eventLongitude | Longitude of event location coordinates | Body | Float |

* Response Messages
  * 201: Post successful.
  * 400: Event details not sufficient for proceeding.

## Get Weather
'GET /api/v1.0/weather/<string:city>/<int:year>/<int:month>/<int:day>'

* Author: [Şefika Akman](https://github.com/sseff)

* Definition: It gets data from a third party API by looking city, year, month and day and selects some elements of this data. 

* Example Response Value
    ```javascript
    {
        "humidity":"",
        "max_temp": 36, "min_temp": 20,
        "the_temp": 25,
        "weather_state_name": "",
        "wind_speed": 5
    }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | city | city that the weather condition asked | Path | String |
    | year | year of date | Path | Integer |
    | month | month of date | Path | Integer |
    | day | day of date | Path | Integer |

* Response Messages
  * 200: Success
  * 500: Internal server error

## Get Sport Types
`GET /api/v1.0/sportTypes`

* Author: [Doğukan Akar](https://github.com/CenekSanzak)

* Definition: It returns a list of sport types with their description, name and icon. It would help user when creating a post. It uses Decathlon's REST API.

* Example Response Value
    ```javascript
    [

        {
            description: "Recreational and touring activity, but also a very… Will you have enough power for the final sprint?", 
            icon: "https://sports-api-production.s3.amazonaws.com/uploads/sport/icon/282/282.svg", 
            name: "Road cycling"
        }
    ]
    ```

* Response Messages
  * 200: Successful

## Get Players
`GET /api/v1.0/events/<int:event_id>/players`

* Author: [Şefika Akman](https://github.com/sseff)

* Definition: It returns players of an event. 

* Example Response Value
    ```javascript
    [

        {
            "event_id": 52,
            "players": ""
        }
    ]
    ```

* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | event_id | id of an event | Path | Integer |
    | players | players of an event | Body | List |

* Response Messages
  * 200: Successful
  * 404: Not found

# Spectator
## Post Spectator
`POST /api/v1.0/events/<int:event_id>/spectators`

* Author: [İbrahim Kağan Bayat](https://github.com/ibrahimbayat)

* Definition: This method takes a parameter event id for a user to apply to this event, also this method takes another parameter as body which is the user id  of the spectator. Method checks if there is an event exist with the given parameter. If there is no event with given parameter it returns an error. Functions checks if there is a user with given user id. If user exists, function adds it to the spectator list of the event. If user doesn't exists, a random user will be generated with a third party api and added to both user table and spectator list of the given event.

* Example Response Value
    ```javascript
    {
        "eventId": 48,
        "eventTitle": "Tennis Game for Everyone",
        "applicantId": 12,
        "applicantNickname": "Florina_Marsh",
        "applicationServerTime": "08/06/2021 00:39:12"
    }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | event_id | Id of an event post | Path | Integer |
    | user_id | Id of an applying user | Body | Integer |
* Response Messages
  * 201: Created
  * 404: Not found




## Get Spectator
`GET /api/v1.0/events/<int:event_id>/spectators`

* Definition: It gets the id of an event as request parameter and returns a list of ids of spectators of the event.

* Author: [Doğukan Akar](https://github.com/CenekSanzak)

* Example Response Value
    ```javascript
    {
        "event_id": 4520,
        "spectators":[
            21385,
            12544
        ]
    }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | event_id | Id of an event post | Path | Integer |
* Response Messages
  * 200: Successful
  * 404: Not found

# Player
## Apply as Player
`POST /api/v1.0/events/<int:event_id>/players`
* Author: [Ege Can Kaya](https://github.com/ege-kaya)

* Definition: It gets the ID of an event as request parameter and the ID of an applying user from the request body and adds that user to the list of players for that event. In the case of a non-existing user, a new randomly-generated user is created using a 3rd party API, randomAPI. This randomly-generated user is added to the database table for users and then added to the list of players for the event.

* Example Response Value
    ```
    {
        "eventId": 1,
        "eventTitle": "Tennis Game for Everyone",
        "applicantId": 128,
        "applicantNickname": "ila_karabulut54",
        "applicationServerTime": "07/06/2021 16:57:25"
    }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | event_id | Id of an event post | Path | Integer |
    | user_id | Id of an applying user | Body | Integer |
* Response Messages
  * 201: Created
  * 404: Not found

## Get Players by ID
`GET /api/v1.0/events/<int:event_id>/players`

* Author: [Şefika Akman](https://github.com/sseff)

* Definition: This function gets an ID of event as request parameter and gets players of that event. 

* Example Response Value
    ```javascript
    {
        "user_id" = 423452658562341
        "nickname" = "salim"
        "first_name" = "salih"
        "last_name" = "akyel"
        "biography" = "from Izmir"
        "birth_year" = 1977
        "avatar" = "yellow.png"
        "location" = "Istanbul"
        "fav_sport_1" = "football"
        "fav_sport_2" = "voleyball"
        "fav_sport_3" = "socker"
        "badge_1" = ""
        "badge_2" = ""
        "badge_3" = ""
        "privacy" = true
    }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | event_id | Id of an event post | Path | Integer |
* Response Messages
  * 404: Not found

# Comment 
## Get Comments
`GET /api/v1.0/events/<id:event_id>/comments

* Author: [İbrahim Kağan Bayat](https://github.com/ibrahimbayat)

* Definition: This method takes a parameter post id and looks to the comment table in the database if there is a comment with the given ID. If there is no comment with the given ID it returns error 404 with an error message **There is no comment with this postid**. If there is a comment with given ID it returns success code with the content of the comment

* Example Response Value
    ```
   {
    "comment": "Thisisacomment"
   }
    ```

* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | event_id | Id of the event| Path | Integer |
    
* Response Messages
  * 200: successful
  * 404: Not found
## Post Comment
`POST /api/v1.0/events/<int:event_id>/comments`

* Author: [Berkay Döner](https://github.com/berkaydoner)

* Definition: This method takes an event_id as a path parameter, user_id and comment as post parameters and adds the given comment to database. First,
event_id and user_id is checked to ensure that there is a post and a user with given id's. If this check is satisfied, comment is added to database and it is returned as a json object.
* Example Response Value

```javascript
{
    "comment": "Was a very good match, thanks!",
    "commentDate": "10/06/2021 17:44:28",
    "ownerID": "1",
    "postID": 1
}
```
* Parameters

    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | event_id | Id of an event post | Path | Integer |
    | user_id | Id of a user | Body | Integer |
    | comment | Comment String | Body | String |
* Response Messages
  * 201: If the comment was posted successfully, json object is returned as above.
  * 404: If the either event_id or user_id is invalid. Ex:

   ```{'error': 'There is no post with given ID'}```
## Get Comment By ID
`GET /api/v1.0/events/<int:event_id>/comments/<int:comment_id>`

* Author: [Berkay Döner](https://github.com/berkaydoner)

* Definition: This method takes event_id and comment_id parameters from the path, and returns the comment associated with these ID's. It applies three checks for the parameters, it checks if the event_id and comment_id are valid ID's associated with some event and comment. Also, it checks if the comment is a comment of the given event. If so, comment is returned as a json object.
* Example GET Request

```api/v1.0/events/1/comments/2```

* Example Response Value

```javascript
{
    "comment": "Was a nice match.",
    "commentDate": "2021-09-06 22:46:46",
    "commentID": "2",
    "ownerID": "1",
    "postID": "1"
}
```
* Parameters

    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | event_id | Id of an event post | Path | Integer |
    | comment_id | Id of the comment of post | Path | Integer |
* Response Messages
  * 200: If the comment was fetched successfully, json object is returned as above.
  * 404: If event_id or comment_id is invalid, or the comment is not a comment of the given event. Ex:

   ```{'error': 'There is no comment with given ID'}```
# Answer
## Get Answers
`GET /api/v1.0/<int:post_id>/comments/<int:comment_id>/answers`

* Author: [Doğukan Akar](https://github.com/CenekSanzak)

* Definition: It gets a post id and a comment id as path parameters. Firstly it checks if post and comment with given ids are existing in database, aborts 404 error if they are not. It returns a json that includes comment id and a list of answers. Answer contains the answer text, answer id and id of the user who writed the answer.

* Example Response Value
    ```javascript
    {
        "comment_id": 2455,
        "answers": [
            {
                "answer_id": 452,
                "answer": "Yes, you can",
                "owner_id":543
            }
        ]
    }
    ```

    
   
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | post_id | Id of an event post | Path | Integer |
    | comment_id | Id of the comment of post | Path | Integer |
* Response Messages
  * 200: Successful
  * 404: Not found

## Post Answer
`POST /api/v1.0/<int:post_id>/comments/<int:comment_id>/answers`

* Author: [Doğukan Akar](https://github.com/CenekSanzak)

* Definition: It gets a post id and a comment id as path parameters and comment and answer as request body. Firstly it checks if post, comment and user with given ids are existing in database, aborts 404 error if they are not. It posts the answer to the database and it returns a json that includes success status and id of the answer.

* Example Response Value
    ```javascript
    {
        "success": true,
        "answer_id": 5432
    }
    ```

    
   
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | post_id | Id of an event post | Path | Integer |
    | comment_id | Id of the comment of post | Path | Integer |
    | owner_id | Id of the user who own the answer | Body | Integer |
    | answer | Content of the answer | Body | string |
* Response Messages
  * 200: Successful
  * 404: Not found
# Equipment
## Get Equipment By Id

`GET /api/v1.0/equipment/<equipmentId>`
* Author: [Ahmet Necip Görgülü](https://github.com/bounswe/2021SpringGroup2/wiki/Ahmet-Necip-G%C3%B6rg%C3%BCl%C3%BC)
* Definition: It gets the equipmentId of an equipment as parameter and returns the equipment's attributes.

* Example Response Value
    ```javascript
    {
        "equipments": {
            "content": "I have a pair of shoes in good condition that i want to sell.", 
            "equipment type": "Shoes", 
            "equipmentId": 2, 
            "link": "letgo.com/245323", 
            "ownerId": 1, 
            "title": "Tennis rackets for sale!", 
            "website name": "letgo"
        }
    }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | equipmentId | Id of an equipment | Path | Integer |
* Response Messages
  * 200: Successful
  * 404: Not found

## Get Equipment

`GET /api/v1.0/equipments/`

* Author: [Ömer Arslan](https://github.com/omerarslnn)

* Definition: It gets a randomly generated equipment from a third party api ([randomapi](https://randomapi.com/api/57yc6ybc?key=EORH-HSZQ-D084-2TU0)) and returns some of the selected equipment attributes.

* Example Response Value
    ```javascript
    {
        "equipmentId": 3,
        "ownerId": 5,
        "title": "old racket",
        "location": "Arizona"
    }
    ```
* Response Messages
  * 200: Successful
  * 500: Internal Server Error

## Equipment Search

`GET /api/v1.0/search-equipment-type/<string:equipmentType>`

* Author: [Ömer Arslan](https://github.com/omerarslnn)

* Definition: It searches the equipment that has the specific equipment type and returns that equipment's attributes.

* Example Response Value
    ```javascript
    {
        "equipments": {
            "content": "I have a pair of shoes in good condition that i want to sell.", 
            "equipment type": "Shoes", 
            "equipmentId": 2, 
            "link": "letgo.com/245323", 
            "ownerId": 1, 
            "title": "Tennis rackets for sale!", 
            "website name": "letgo",
            "location": "Istanbul"

        }
    }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | equipmentType | Type of an equipment | Path | String |
* Response Messages
  * 200: Successful
  * 404: Not found

`GET /api/v1.0/search-equipment-location/<string:location>`

* Author: [Ömer Arslan](https://github.com/omerarslnn)

* Definition: It searches the equipment according to equipment location and returns that equipment's attributes.

* Example Response Value
    ```javascript
    {
        "equipments": {
            "content": "I have a pair of shoes in good condition that i want to sell.", 
            "equipment type": "Shoes", 
            "equipmentId": 2, 
            "link": "letgo.com/245323", 
            "ownerId": 1, 
            "title": "Tennis rackets for sale!", 
            "website name": "letgo"
            "location": "Ankara"
        }
    }
    ```
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | location | Location of an equipment | Path | String |
* Response Messages
  * 200: Successful
  * 404: Not found

## Post Equipment

`POST '/api/v1.0/equipments'`

* Author: [Mehmet Saraçoğlu](https://github.com/bounswe/2021SpringGroup2/wiki/Mehmet-Sara%C3%A7o%C4%9Flu)

* Definition: It creates a new equipment post according to the given information.

* Example Response Value:
    ```javascript
    {
            "content": "I have a pair of shoes in good condition that i want to sell.", 
            "equipment type": "Shoes", 
            "equipmentId": 2, 
            "link": "letgo.com/245323", 
            "ownerId": 1, 
            "title": "Tennis rackets for sale!", 
            "website name": "letgo"
            "location": "Istanbul"
    }
    ```
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | content | user ID | Body | String |
    | equipment_type | Type of the equipment | Body | String |
    | equipmentId | ID of the equipment | Body | String |
    | link | link of the website | Body | String |
    | ownerId | ID of the owner | Body | String |
    | title | title | Body | String |
    | website_name | website name of the link | Body | String |
    | location | location | Body | String |

* Response Messages
  * 201: Created with Success
  * 400: Bad Request

# Follow
## Get Followers

`GET /api/v1.0/users/<id:user_id>/followers`

* Author: [Ege Can Kaya](https://github.com/ege-kaya)

* Definition: It gets the ID of a user as parameter and returns the followers of that user.

* Example Response Value
    ```javascript
    {
        "followerId": [6, 9, 20, 23, 30, 74, 77, 128] 
    }
    ```
   
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | user_id | Id of a user | Path | Integer |
* Response Messages
  * 200: Successful
  * 404: Not found 

## Follow User

`POST /api/v1.0/users/<int:user_id>/followers`

* Author: [Kerem Zaman](https://github.com/KeremZaman)

* Definition: It gets the IDs of followed and following users as parameter and adds the new follow relation to the database.

* Example Response Value
    ```javascript
    {
        "follower_id":1,
        "following_id":1
    }
    ```
   
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | user_id | Id of a user | Path | Integer |
    | follower_id | Id of new follower | Body | Integer |
* Response Messages
  * 201: Created
  * 404: Not found 

# Block
## Post Block

`POST /api/v1.0/<id:user_id>/blocked-users`

* Author: [Ömer Arslan](https://github.com/omerarslnn)

* Definition: It posts the blocked IDs of the user and adds the blocked IDs to the database.

* Example Response Value
    ```javascript
    {
        "blocked_id":2,
        "blocking_id":1
    }
    ```
   
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | user_id | Id of blocking user | Path | Integer |
    | blocked_id | Id of blocked user | Body | Integer |
    
* Response Messages
  * 201: Successful
  * 404: Not found 

## Get Blocked Users

`GET /api/v1.0/users/<int:user_id>/blocked-users`

* Author: [Bengisu Özaydın](https://github.com/supiket)

* Definition: Returns the ID's of blocked user by the user having the given ID.

* Example Response Value
    ```javascript
    {
        "blocked_id":2,
        "blocking_id":1
    }
    ```
   
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    | user_id | ID of blocking user | Body | Integer |
* Response Messages
  * 200: Successful


# Notification
## Post Notification
`POST /api/v1.0/notification`
* Author: [Ahmet Necip Görgülü](https://github.com/bounswe/2021SpringGroup2/wiki/Ahmet-Necip-G%C3%B6rg%C3%BCl%C3%BC)
* Definition: It checks if the recipientId is valid. If it is not it returns 404. If it is it inserts the new notification into the Notification database table.

* Example Response Value
```javascript
     {
            "ID": 3, 
            "date": "22.10.2022", 
            "description": "You have been approved!", 
            "isRead": False, 
            "recipientID": 1, 
            
     }
```        
    
    
* Parameters
    | Parameter | Description | Parameter Type | Data Type | 
    | :---: | :---: | :---: | :---: |
    |ID|ID of the notification|body|BigInteger|
    |description|description of notification|body|String|
    |recipientId|Id of the recipient|body|BigInteger|
* Response Messages
  * 201: Created
  * 404: Not found 

## Get Notification
`GET /api/v1.0/notification`

* Author: [Şefika Akman](https://github.com/sseff)

* Definition: It gets notifications of a user by looking his/her user_id and return notifications.

* Example Response Value
```javascript
     {
            "ID": 54, 
            "date": "12.02.2030", 
            "description": "", 
            "isRead": True, 
            "recipientID": 4, 
            
     }
```        
    
    
* Parameters

There is no parameter.

* Response Messages
  * 200: Successful