## REST APIs
The [REST APIs](https://en.wikipedia.org/wiki/Representational_state_transfer) provide programm access to read and write Gamification data.

### New version

| url | method | body | description |
|----|----|----|---|
| /achieve/daily | POST | {"from":"max", "description":"Daily report"} | add points for daily report |
| /achieve/thanks | POST | {"from":"max",  "to":"bill", "description":"Help with quiz"} | add points for thanks one user by another |
| /achieve/codenjoy | POST | {"from":"max", "firstPlace":"john", "secondPlace":"bob", "thirdPlace":"alex"}| add points for codenjoy winners|
| /user/achieveDetails | POST | {"toIds":["max", "john"]} | get achievement details for some users |
| /user/pointSum | GET | | get total points for all users |
Content-Type: application/json for POST method

### Old version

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


