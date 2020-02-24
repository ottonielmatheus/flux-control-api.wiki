## Users
Users are the entities that handle the system, it will serve both for authentication and for signing actions performed on the system.

| prop | description |
|------|-------------|
| name | used to identify the user |
| email | used for sigin on the system and for sending system notifications |
| password | user validation |
| role | is the user's role in the system, used to limit or authorize access to resources |
| token_id | is a temporary key for the user to perform some action |

### API
#### `/api/users`

| authorized for | method | uri | description |
|----------------|:------:|-----|-------------|
| anonymous | **POST** | `/login` | authenticates the user in the system |
| all | **GET** | `/get/:id` | search for a specific user |
| all | **GET** | `/` | search for all users |
| manager, admin | **POST** | `/add` | add a user to the system |
| manager, admin | **POST** | `/requestPassword` | sends a new password request to an user |
| anonymous | **PUT** | `/setPassword` | sets the password for a specific user |
| manager, admin | **PATCH** | `/change` | updates a user's data in the system |
| manager, admin | **DELETE** | `/remove/:id` | inactivates a user in the system |

