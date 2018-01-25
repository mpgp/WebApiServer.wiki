# Available actions
- [Authentication](#authentication)
- [CheckToken](#checktoken)
- [Register](#register)
# Validation Errors
- [Login](#login)
- [Password](#password)
----
## Available actions
### Authentication
  Returns json data about a user authentication.

* **URL**

  /api/account

* **Method:**

  `POST`

* **Body Params**
 
   `Login=[string]&Password=[string]`

* **Success Response:**

    **Content:** `{ authToken: "f5981hasdh1jas8912345" }`
 
* **Error Response:**

    **Content:** `{ errors: [ "LOGIN.NOT_FOUND" ] }`

* **Sample Call:**

  ```javascript
    var payload = {
        Login: 'username2O18',
        Password: '~$up3r_p@$$w0rd'
    };
    fetch('http://localhost:5000/api/account', {
        method: 'POST',
        body: JSON.stringify(payload),
        headers: {
            'Accept': 'application/json, text/plain, */*',
            'Content-Type': 'application/json'
        }
    })
        .then((response) => response.text())
        .then((data) => console.log(data));
  ```
----
### CheckToken
  Returns json data about a userToken validation.

* **URL**

  /api/account

* **Method:**

  `PATCH`

* **Body Params**
 
   `Token=[string]`

* **Success Response:**

    **Content:** `{ status: 1 }`
 
* **Error Response:**

    **Content:** `{ status: 0 }`

* **Sample Call:**

  ```javascript
    var payload = {
        Token: 'f5981hasdh1jas8912345'
    };
    fetch('http://localhost:5000/api/account', {
        method: 'PATCH',
        body: JSON.stringify(payload),
        headers: {
            'Accept': 'application/json, text/plain, */*',
            'Content-Type': 'application/json'
        }
    })
        .then((response) => response.text())
        .then((data) => console.log(data));
  ```
----
### Register
  Returns json data about a user register.

* **URL**

  /api/account

* **Method:**

  `PUT`

* **Body Params**
 
   `Login=[string]&Password=[string]`

* **Success Response:**

    **Content:** `{ authToken: "f5981hasdh1jas8912345" }`
 
* **Error Response:**

    **Content:** `{ errors: [ "LOGIN.ALREADY_EXISTS" ] }`

* **Sample Call:**

  ```javascript
    var payload = {
        Login: 'username2O18',
        Password: '~$up3r_p@$$w0rd'
    };
    fetch('http://localhost:5000/api/account', {
        method: 'PUT',
        body: JSON.stringify(payload),
        headers: {
            'Accept': 'application/json, text/plain, */*',
            'Content-Type': 'application/json'
        }
    })
        .then((response) => response.text())
        .then((data) => console.log(data));
  ```
----
## Validation Errors
### Login
- LOGIN.REQUIRED - Login is required
- LOGIN.MIN_LENGTH - Login must be a minimum of 3 characters
- LOGIN.MAX_LENGTH - Login must be a maximum of 12 characters
- LOGIN.REGEX - The Login can consist only of letters and numbers
### Password
- PASSWORD.REQUIRED - Password is required
- PASSWORD.MIN_LENGTH - Password must be a minimum of 8 characters
- PASSWORD.MAX_LENGTH - Password is too long