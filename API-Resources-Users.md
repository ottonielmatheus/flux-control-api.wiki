## Users
Users are the entities that handle the system, it will serve both for authentication and for signing actions performed on the system.

| prop | type | description |
|------|------|-------------|
| **id** | int | used by the system for identification |
| **name** | string | used to identify the user |
| **email** | string | used for sigin on the system and for sending system notifications |
| **password** | string | user validation |
| **role** | string | is the user's role in the system, used to limit or authorize access to resources |
| **token_id** | string | is a temporary key for the user to perform some action |
| **created_at** | datetime | indicates the date this user was entered into the system |
| **inactive** | boolean | indicates whether the user is active or not in the system |

#### Client object
```javascript
{
    "id": 1,
    "name": "Fulano de Tal",
    "email": "email@example.com",
    "role": "operator" | "manager" | "admin",
    "created_at": "2020-02-20T01:20:00.000Z",
    "inactive": 0
}
```
### API
#### `/api/users`

| route | method | authorized for | description |
|----------------|:------:|-----|-------------|
| `/login`| **POST** | no auth needed | authenticates the user in the system |
| `/get/:id`| **GET** | `all`  | search for a specific user |
| `/` | **GET** | `all` | search for all users |
| `/add`| **POST** | `manager`, `admin`  | add a user to the system |
| `/request-password` | **POST** | `manager`, `admin` | sends a new password request to an user |
| `/set-password` | **PUT** | no auth needed | sets the password for a specific user |
| `/change` | **PATCH** | `manager`, `admin` | updates a user's data in the system |
| `/remove/:id` | **DELETE** | `manager`, `admin` | inactivates a user in the system |

#### Requests & Responses
 - **Observation:** All users who do not have a position to access a given route will result in **403 forbidden**

##### **POST** `/login`
**body request:**
```javascript
{
    "email": "email@example.com",
    "password": "mypassword123"
}
```
**responses:**
- ###### 200 OK
```javascript
{
    "token": "bearer token",
    "message": "user_authenticated"
}
```
- ###### 401 Unauthorized
```javascript
{ "message": "wrong_credentials" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---
##### **GET** `/get/:id` 
**uri request:** `/get/1`

**responses:**
- ###### 200 OK
```javascript
{ "user": { User } }
```
- ###### 404 Not Found
```javascript
{ "message": "user_not_found" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---
##### **GET** `/` 
**uri request:** `/`

**responses:**
- ###### 200 OK
```javascript
{ "items": [{ User }, ...] }
```
- ###### 404 Not Found
```javascript
{ "message": "no_user_registered" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---
##### **POST** `add/` 
**body request:**
```javascript
{
    "name": "Fulano de Tal",
    "email": "email@example.com",
    "role": "operator" | "manager" | "admin"
}
```
**responses:**
- ###### 201 Created
```javascript
{ "user_added": { User } }
```
- ###### 406 Not Acceptable
```javascript
{ "message": "invalid_user" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---
##### **POST** `request-password/` 
**body request:**
```javascript
{
    "id": 1,
    "name": "Fulano de Tal",
    "email": "email@example.com"
}
```
**responses:**
- ###### 202 Accepted
```javascript
{ "message": "email_sended" }
```
- ###### 304 Not Modified
```javascript
{ "message": "email_not_sended" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---
##### **PUT** `set-password/` 
**body request:**
```javascript
{
    "password": "mypassword123",
    "token_id": "token"
}
```
**responses:**
- ###### 202 Accepted
```javascript
{ "message": "password_defined" }
```
- ###### 304 Not Modified
```javascript
{ "message": "password_not_defined" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---
##### **PATCH** `change/` 
**body request:**
```javascript
{
    "id": 1,
    "name": "Fulano de Tal",
    "email": "email@example.com",
    "role": "operator" | "manager" | "admin"
}
```
**responses:**
- ###### 202 Accepted
```javascript
{ "message": "user_changed" }
```
- ###### 304 Not Modified
```javascript
{ "message": "user_not_changed" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---
##### **DELETE** `remove/:id` 
**uri request:** `remove/1`

**responses:**
- ###### 202 Accepted 
```javascript
{ "message": "user_deleted" }
```
- ###### 304 Not Modified
```javascript
{ "message": "user_not_deleted" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---

