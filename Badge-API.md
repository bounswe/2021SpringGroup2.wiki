## Get badge by name

`GET 'api/badges/<badge_name>/'`

* Definition: Allows a user to fetch a badge by name

* Example Response Value:
    ```javascript
    { 
         "@context": "https://www.wikidata.org/wiki/Q491",       
         "type": "Badge",
         "name": "Friendly",
         "content": "This user is friendly towards other team players",
         "icon": {
             "type": "Image",
             "content":<base64_string>
         }
                  
    } 
   ```

* Response Messages
  * 200: OK
  * 400: Bad request

## Get all badges

`GET 'api/badges/'`

* Definition: Allows a user to fetch all badges in the database

* Example Response Value:
    ```javascript
    { 
        "@context": "https://www.w3.org/ns/activitystreams",
        "summary": "Badge list",
        "type": "Collection",
        "totalItems": 2,
        "items": [ 
            { 
                "object": {
                    "type": "Badge",
                    "name": "Friendly",
                    "@context": "https://www.wikidata.org/wiki/Q491",
                    "content": "This user is friendly towards other team players",
                    "icon": {
                         "type": "Image",
                         "content":<base64_string>
                    }
                }
            },
            { 
                "object": {
                    "type": "Badge",
                    "name": "Fair play",
                    "@context": " https://www.wikidata.org/wiki/Q995616",
                    "content": "This user plays fairly",
                    "icon": {
                        "type": "Image",
                        "content":<base64_string>
                    }
                }
            } 
        ] 
    } 
   ```

* Response Messages
  * 200: OK
  * 400: Bad request