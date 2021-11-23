## Get event by id

`GET 'eventposts/<id of event>'`

* Author: İbrahim Kağan Bayat

* Definition: Allows a user to fetch an event from database

* Example Response Value:
    ```javascript
    {
        "@context": "https://www.w3.org/ns/activitystreams",
        "summary": "Sally created an event",
        "type": "Create",
        "actor": {
            "type": "Person",
            "name": "Sally"
        },
        "object": {
            "type": "Event",
            "name": "A Simple Event",
            "postId": "",
            "ownerId": "",
            "content": "",
            "title": "Beginner friendly tennis game",
            "creationDate": "2014-11-31T23:00:00-08:00",
            "lastUpdateDate": "2014-11-31T23:00:00-08:00",
            "numberOfClicks": 0,
            "location": {
                "name": "Etiler Tennis Club",
                "type": "Place",
                "longitude": 12.34,
                "latitude": 56.78,
                "altitude": 90,
                "units": "m"
            },
            "eventDate": "2014-12-31T23 00 00-08 00",
            "eventSport": "Tennis",
            "eventMinAge": 16,
            "eventMaxAge": 18,
            "eventMinSkillLevel": 1,
            "eventMaxSkillLevel": 5,
            "eventPlayerCapacity": 12,
            "eventSpectatorCapacity": 12,
            "eventApplicants": [1,2,3],
            "eventPlayers": [1,2,3]
        }
    } 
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

