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