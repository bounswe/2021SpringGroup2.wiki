# User
# Event
# Spectator
## Get Spectator
`GET /api/v1.0/events/\<int:event_id\>/spectators`

* Definition: It gets the id of an event as request parameter and returns a list of ids of spectators of the event.

* Example Response Value
    ```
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
    | user_id | Id of an applying user | Path | Integer |
* Response Messages
  * 201: Created
  * 404: Not found

# Comment 
# Answer
# Equipment
## Get Equipment

`GET /api/v1.0/equipment/\<equipmentId>/`

* Definition: It gets the equipmentId of an equipment as parameter and returns the equipment's attributes.

* Example Response Value
    ```
    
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
# Follow 
# Block
# Notification
