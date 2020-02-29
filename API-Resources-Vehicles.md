## Vehicles
The vehicle is the most important entity in the system, since it will always be manipulated. They have unique identifications and belong to companies.

| prop | type | description |
|------|------|-------------|
| **id** | int | used by the system for identification |
| **number** | int | used to identify the a vehicle from a company |
| **license_plate** | string | used to identify vehicle |
| **last_record** | LastRecord | indicates the last entry or exit record for this vehicle |
| **company_id** | int | used to indicate which company it belongs to |
| **created_at** | datetime | indicates the date this vehicle was entered into the system |
| **inactive** | boolean | indicates whether the vehicle is active or not in the system |

#### Client object
```javascript
{
    "id": 1,
    "number": 2020,
    "license_plate": "ABC-1234",
    "last_record": { moment: "2020-02-20T01:20:00.000Z", departure: true }
    "company_id": 3,
    "created_at": "2020-02-20T01:20:00.000Z",
    "inactive": 0
}
```
### API
#### `/api/vehicles`

| route | method | authorized for | description |
|----------------|:------:|-----|-------------|
| `/get/:id` | **GET** | `all` | search for a specific vehicle |
| `/` | **GET** | `all` | search for all vehicles |
| `/search?query=` | **GET** | `all` | searches and filters all vehicles by a parameter |
| `/garage` | **GET** | `all` | searches for all vehicles in the garage |
| `/arrival/:id` | **POST** | `all` | register a vehicle entering in the garage |
| `/departure/:id` | **PUT** | `all` | register a vehicle leaving the garage |
| `/add` | **POST** | `manager`, `admin` | add a vehicle to the system |
| `/change` | **PATCH** | `manager`, `admin` | updates a vehicle's data in the system |
| `/remove/:id` | **DELETE** | `manager`, `admin` | inactivates a vehicle in the system |

#### Requests & Responses
 - **Observation:** All users who don't have a position to access a given route will result in **403 forbidden**

##### **GET** `/get/:id` 
**uri request:** `/get/1`

**responses:**
- ###### 200 OK
```javascript
{ "vehicle": { Vehicle } }
```
- ###### 404 Not Found
```javascript
{ "message": "vehicle_not_found" }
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
{ "items": [{ Vehicle }, ...] }
```
- ###### 404 Not Found
```javascript
{ "message": "no_vehicle_registered" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---
##### **GET** `/search?query=` 
**uri request:** `/search?query=ABC`

**responses:**
- ###### 200 OK
```javascript
{ "items": [{ Vehicle }, ...] }
```
- ###### 404 Not Found
```javascript
{ "message": "vehicle_not_found" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---
##### **GET** `/garage` 
**uri request:** `/garage`

**responses:**
- ###### 200 OK
```javascript
{ "items": [{ Vehicle }, ...] }
```
- ###### 404 Not Found
```javascript
{ "message": "empty_garage" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---
##### **POST** `/arrival/:id` 
**uri request:** `/arrival/1`

**responses:**
- ###### 202 Accepted
```javascript
{ "message": "arrival_registered" }
```
- ###### 406 Not Acceptable
```javascript
{ "message": "arrival_not_registered" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---
##### **PUT** `/departure/:id` 
**uri request:** `/departure/1`

**responses:**
- ###### 202 Accepted
```javascript
{ "message": "departure_registered" }
```
- ###### 406 Not Acceptable
```javascript
{ "message": "departure_not_registered" }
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
    "number": 2020,
    "license_plate": "ABC-1234",
    "company_id": 3
}
```
**responses:**
- ###### 201 Created
```javascript
{ "vehicle_added": { Vehicle } }
```
- ###### 406 Not Acceptable
```javascript
{ "message": "invalid_vehicle" }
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
    "number": 2020,
    "license_plate": "ABC-1234",
    "company_id": 3
}
```
**responses:**
- ###### 202 Accepted
```javascript
{ "message": "vehicle_changed" }
```
- ###### 304 Not Modified
```javascript
{ "message": "vehicle_not_changed" }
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
{ "message": "vehicle_deleted" }
```
- ###### 304 Not Modified
```javascript
{ "message": "vehicle_not_deleted" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---

