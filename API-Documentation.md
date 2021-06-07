# User
# Event
# Spectator
## Get Spectator
GET /api/v1.0/events/\<int:event_id\>/spectators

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
# Follow 
# Block
# Notification
