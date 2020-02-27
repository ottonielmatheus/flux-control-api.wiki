## Companies
The companies are the engines of the system, since they are the ones that have fleets that will be manipulated by the system. It is this entity that is charged for the use.

| prop | type | description |
|------|------|-------------|
| **id** | int | used by the system for identification |
| **name** | string | used to identify the company |
| **thumbnail** | string | used for show company logo |
| **color** | string | used to assist in identification in graphics, etc... |
| **created_at** | datetime | indicates the date this company was entered into the system |
| **inactive** | boolean | indicates whether the company is active or not in the system |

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

| route | method | authorized for | description |
|----------------|:------:|-----|-------------|
| `/get/:id` | **GET** | `all` | search for a specific company |
| `/` | **GET** | `all` | search for all companies |
| `fleet/:id` | **GET** | `all` | get a company's fleet |
| `/add` | **POST** | `manager`, `admin` | add a company to the system |
| `/change` | **PATCH** | `manager`, `admin` | updates a company's data in the system |
| `/remove/:id` | **DELETE** | `manager`, `admin` | inactivates a company in the system |

#### Requests & Responses
- **Observation:** All users who do not have a position to access a given route will result in **403 forbidden**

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
    "thumbnail": { File (png | jpg | jpeg) },
    "color": "#F1F1F1"
}
```
**responses:**
- ###### 201 Created
```javascript
{ "company_added": { Company } }
```
- ###### 406 Not Acceptable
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
- ###### 304 Not Modified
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
- ###### 202 Accepted 
```javascript
{ "message": "company_deleted" }
```
- ###### 304 Not Modified
```javascript
{ "message": "company_not_deleted" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---

