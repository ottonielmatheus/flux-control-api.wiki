## Companies
The companies are the engines of the system, since they are the ones that have fleets that will be manipulated by the system. It is this entity that is charged for the use.

| prop | type | description |
|------|------|-------------|
| **id** | int | used by the system for identification |
| **name** | string | used to identify the company |
| **thumbnail** | string | used for show company logo |
| **color** | string | used to assist in identification in graphics, etc... |
| **created_at** | datetime | indicates the date this company was entered into the system |
| **inactive** | boolean | indicates whether the user is active or not in the system |

#### Client object
```javascript
{
    "id": 1,
    "name": "Empresa Tal",
    "thumbnail": "http://image-url.com/image.png",
    "color": "#F1F1F1",
    "created_at": "2020-02-20T01:20:00.000Z",
    "inactive": 0
}
```
### API
#### `/api/companies`

| authorized for | method | route | description |
|----------------|:------:|-----|-------------|
| all | **GET** | `/get/:id` | search for a specific company |
| all | **GET** | `/` | search for all companies |
| all | **GET** | `fleet/:id` | get a company's fleet |
| manager, admin | **POST** | `/add` | add a company to the system |
| manager, admin | **PATCH** | `/change` | updates a company's data in the system |
| manager, admin | **DELETE** | `/remove/:id` | inactivates a company in the system |

#### Requests & Responses
##### **GET** `/get/:id` 
**uri request:** `/get/1`

**responses:**
- ###### 200 OK
```javascript
{ "company": { Company } }
```
- ###### 404 Not Found
```javascript
{ "message": "company_not_found" }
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
{ "items": [{ Company }, ...] }
```
- ###### 404 Not Found
```javascript
{ "message": "no_company_registered" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---
##### **GET** `/fleet/:id` 
**uri request:** `/fleet/1`

**responses:**
- ###### 200 OK
```javascript
{ "fleet": [{ Vehicle }, ...] }
```
- ###### 404 Not Found
```javascript
{ "message": "company_doesnt_have_fleet" }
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
    "name": "Empresa Tal",
    "thumbnail": "http://image-url.com/image.png",
    "color": "#F1F1F1"
}
```
**responses:**
- ###### 201 Created
```javascript
{ "company_added": { Company } }
```
- ###### 406 Not acceptable
```javascript
{ "message": "invalid_company" }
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
    "name": "Empresa Tal",
    "thumbnail": "http://image-url.com/image.png",
    "color": "#F1F1F1"
}
```
**responses:**
- ###### 202 Accepted
```javascript
{ "message": "company_changed" }
```
- ###### 304 Not modified
```javascript
{ "message": "company_not_changed" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---
##### **DELETE** `remove/:id` 
**uri request:** `remove/1`

**responses:**
- ###### 200 Accepted 
```javascript
{ "message": "company_deleted" }
```
- ###### 304 Not modified
```javascript
{ "message": "company_not_deleted" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---

