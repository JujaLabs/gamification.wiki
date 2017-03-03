## REST APIs
The [REST APIs](https://en.wikipedia.org/wiki/Representational_state_transfer) provide programm access to read and write Gamification data.

Content-Type: application/json for POST method

---

<table>
  <tr>  
    <th width = "250">url</th>
    <th width = "100">method</th>
    <th width = "450">description</th>
  </tr>
  <tr>
    <td width = "250"><h2>/achieve/daily</h2></td>
    <td width = "100">POST</td>
    <td width = "450">add points for daily report</td>
  </tr>
</table>

<table>
  <tr>  
    <th width = "400">request</th>
    <th width = "400">database document</th>
  </tr>
  <tr>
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
</table>

---

<table>
  <tr>  
    <th width = "250">url</th>
    <th width = "100">method</th>
    <th width = "450">description</th>
  </tr>
  <tr>
    <td width = "250"><h2>/achieve/thanks</h2></td>
    <td width = "100">POST</td>
    <td width = "450">add points for thanks one user by another</td>
  </tr>
</table>

<table>
  <tr>  
    <th width = "400">request</th>
    <th width = "400">database documents</th>
  </tr>
  <tr>
    <td width = "400">
      <pre lang="js">
{
  "from":"max",  
  "to":"bill", 
  "description":"Help with quiz"
}     </pre>
    </td>
    <td width = "400">
      <pre lang="js">
{
  "from":"max",
  "to":"bill",
  "point":1,
  "description":"Help with quiz",
  "sendDate":"2017-02-28",
  "type":"THANKS"
}

For  two thanks per day 
user gives thanks to himself:

{
  "from":"max",
  "to":"max",
  "point":1,
  "description":"Issued two thanks",
  "sendDate":"2017-02-28",
  "type":"THANKS"
}</pre>
    </td>
  </tr>
</table>

---

<table>
  <tr>  
    <th width = "250">url</th>
    <th width = "100">method</th>
    <th width = "450">description</th>
  </tr>
  <tr>
    <td width = "250"><h2>/achieve/codenjoy</h2></td>
    <td width = "100">POST</td>
    <td width = "450">add points for codenjoy winners</td>
  </tr>
</table>

<table>
  <tr>  
    <th width = "400">request</th>
    <th width = "400">database documents</th>
  </tr>
  <tr>
    <td width = "400">
      <pre lang="js">
{
  "from":"max", 
  "firstPlace":"john", 
  "secondPlace":"bob", 
  "thirdPlace":"alex"
}  
      </pre>
    </td>
    <td width = "400">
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
</table>

---

<table>
  <tr>  
    <th width = "250">url</th>
    <th width = "100">method</th>
    <th width = "450">description</th>
  </tr>
  <tr>
    <td width = "250"><h2>/user/achieveDetails</h2></td>
    <td width = "100">POST</td>
    <td width = "450">get achievement details for some users</td>
  </tr>
</table>

<table>
  <tr>  
    <th width = "400">request</th>
    <th width = "400">response</th>
  </tr>
  <tr>
    <td width = "400">
      <pre lang="js">
{
  "toIds":["max", "john"]
}  
      </pre>
    </td>
    <td width = "400">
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
</table>

---

<table>
  <tr>  
    <th width = "250">url</th>
    <th width = "100">method</th>
    <th width = "450">description</th>
  </tr>
  <tr>
    <td width = "250"><h2>/user/pointSum</h2></td>
    <td width = "100">GET</td>
    <td width = "450">get total points for all users</td>
  </tr>
</table>

<table>
  <tr>  
    <th width = "400">request</th>
    <th width = "400">response</th>
  </tr>
  <tr>
    <td width = "400"></td>
    <td width = "400">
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
