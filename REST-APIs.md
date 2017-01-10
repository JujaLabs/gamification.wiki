## REST APIs
The [REST APIs](https://en.wikipedia.org/wiki/Representational_state_transfer) provide programmatic access to read and write Gamification data.

| url         | /achieve                              |
|-------------|---------------------------------------|
| method      | post                                  |
| ------------|---------------------------------------|
| body        | {                                     |
|             |   "userFromId": "sasha",              |
|             |   "userToId": "ira",                  |
|             |   "pointCount": 2,                    |
|             |   "description": "good work"          |
|             | }                                     |
|-------------|---------------------------------------|
| description | to add an achievement and receive the |
|             | response with the achievement id      |

| url         | /user/achieveSum                      |
|-------------|---------------------------------------|
| method      | GET                                   |
| ------------|---------------------------------------|
| body        | No data
|-------------|------------------------------------------|
| description | receive the response with                |
|             | list of achievements by user with details|


| url         | /user/achieveDetails                    |
|-------------|-----------------------------------------|
| method      | GET                                     |
| ------------|-----------------------------------------|
| body        | No data
|-------------|-----------------------------------------|
| description | receive the response with               |
|             | list of user and sum their achievements |


