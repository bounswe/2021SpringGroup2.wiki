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

`POST 'api/token/obtain'`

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

`POST 'api/token/refresh'`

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