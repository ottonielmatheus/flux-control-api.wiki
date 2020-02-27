## Flow Records
The records are the basis of the system, everything surrounds this, because the records are responsible for keeping the entrances and exits of the vehicles of the companies so that measures are taken in the future.

| prop | type | description |
|------|------|-------------|
| **id** | int | used by the system for identification |
| **vehicle_id** | int | referred vehicle |
| **arrival** | Record | indicates the arrival time and user who registered |
| **departure** | Record | indicates the departure time and user who registered |
| **inactive** | boolean | indicates whether the vehicle is active or not in the system |

#### Client object
```javascript
{
    "id": 1,
    "vehicle_id": 2,
    "arrival": { 
        "moment": "2020-02-20T01:20:00.000Z",
        "user": 1
    },
    "departure": { 
        "moment": "2020-02-20T01:30:00.000Z",
        "user": 1
    },
    "inactive": 0
}
```
### API
#### `/api/flow/records`

| route | method | authorized for | description |
|----------------|:------:|-----|-------------|
| `/get/:id` | **GET** | `all` | search for a specific record |
| `/` | **GET** | `all` | search for all record |
| `/remove/:id` | **DELETE** | `manager`, `admin` | inactivates a record in the system |

#### Requests & Responses
- **Observation:** All users who do not have a position to access a given route will result in **403 forbidden**

##### **GET** `/get/:id` 
**uri request:** `/get/1`

**responses:**
- ###### 200 OK
```javascript
{ "vehicle": { FlowRecord } }
```
- ###### 404 Not Found
```javascript
{ "message": "record_not_found" }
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
{ "items": [{ FlowRecord }, ...] }
```
- ###### 404 Not Found
```javascript
{ "message": "no_record_registered" }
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
{ "message": "record_deleted" }
```
- ###### 304 Not Modified
```javascript
{ "message": "record_not_deleted" }
```
- ###### 500 Internal Server Error
```javascript
{ "error": "exception message" }
```
---