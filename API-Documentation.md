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
