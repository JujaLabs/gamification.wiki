## REST APIs
The [REST APIs](https://en.wikipedia.org/wiki/Representational_state_transfer) provide programm access to read and write Gamification data.

Content-Type: application/json for POST method

<table>
  <tr>  
    <th>url/method</th>
    <th>description</th>
    <th>request</th>
    <th>response</th>
  </tr>

  <tr>
    <td>/achieve/daily POST</td>
    <td>add points for daily report</td>
    <td>
      <pre lang="js">
{
  "from":"max",
  "description":"Daily report"
}     </pre>
    </td>
    <td>
      <pre lang="js">
{
  "from":"max",
  "to":"max",
  "point":1,
  "description":"Daily report",
  "sendDate":"2017-02-28",
  "type":"DAILY"
}     </pre>
    </td>
  </tr>

  <tr>
    <td>/achieve/thanks POST</td>
    <td>add points for thanks one user by another</td>
    <td>
      <pre lang="js">
{
  "from":"max",  
  "to":"bill", 
  "description":"Help with quiz"
}     </pre>
    </td>
    <td>
      <pre lang="js">
{
  "from":"max",
  "to":"bill",
  "point":1,
  "description":"Help with quiz",
  "sendDate":"2017-02-28",
  "type":"THANKS"
}</pre>
    </td>
  </tr>

  <tr>
    <td>/achieve/codenjoy POST</td>
    <td>add points for codenjoy winners</td>
    <td>
      <pre lang="js">
{
  "from":"max", 
  "firstPlace":"john", 
  "secondPlace":"bob", 
  "thirdPlace":"alex"
}  
      </pre>
    </td>
    <td>
      <pre lang="js">
[
  {
    "from":"max",
    "to":"john",
    "point":5,
    "description": "Codenjoy first place",
    "sendDate":"2017-02-28",
    "type":"CODENJOY"
  },
  {
    "from":"max",
    "to":"bob",
    "point":3,
    "description":"Codenjoy second place",
    "sendDate":"2017-02-28",
    "type":"CODENJOY"
  },
  {
    "from":"max",
    "to":"alex",
    "point":1,
    "description":"Codenjoy third place",
    "sendDate":"2017-02-28",
    "type":"CODENJOY"
  }
]</pre>
    </td>
  </tr>

  <tr>
    <td>/user/achieveDetails POST</td>
    <td>get achievement details for some users</td>
    <td>
      <pre lang="js">
{
  "toIds":["max", "john"]
}  
      </pre>
    </td>
    <td>
      <pre lang="js">
[
  {
    "user": "max",
    "details":[
      {
        "from": "max",
        "to": "max",
        "point": 1,
        "description": "Old daily report",
        "type": "DAILY",
        "id": "58b43c4d35cdfd1270bcd56b",
        "sendDate": "2017-02-28"
      }
    ]
  },
  {
    "user": "john",
    "details": [
      {
        "from": "max",
        "to": "john",
        "point": 5,
        "description": "Codenjoy first place",
        "type": "CODENJOY",
        "id": "58b43f4f35cdfd1270bcd56d",
        "sendDate": "2017-02-28"
      }
    ]
  }
]</pre>
    </td>
  </tr>

  <tr>
    <td>/user/pointSum GET</td>
    <td>get total points for all users</td>
    <td></td>
    <td>
      <pre lang="js">
[
  {
    "to": "bill",
    "point": 1
  },
  {
    "to": "bob",
    "point": 3
  },
  {
    "to": "john",
    "point": 5
  }
]</pre>
    </td>
  </tr>

</table>
