## REST APIs
The [REST APIs](https://en.wikipedia.org/wiki/Representational_state_transfer) provide programm access to read and write Gamification data.

Content-Type: application/json for POST method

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
    <th width = "400">response</th>
  </tr>
  <tr>
    <td>
      <pre lang="js">
{
  "from":"...",
  "description":"..."
}     </pre>
    </td>
    <td>
      <pre lang="js">
[
    “...”
] - array of ids 
      </pre>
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
    <th width = "400">response</th>
  </tr>
  <tr>
    <td width = "400">
      <pre lang="js">
{
  "from":"...",  
  "to":"...", 
  "description":"..."
}     </pre>
    </td>
    <td width = "400">
      <pre lang="js">
First thanks per day:
[ “...” ] - achievement id.

Second thanks per day:
[
    “...”,
    “...”
] - array of ids.	
</pre>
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
    <th width = "400">response</th>
  </tr>
  <tr>
    <td width = "400">
      <pre lang="js">
{
  "from":"...", 
  "firstPlace":"...", 
  "secondPlace":"...", 
  "thirdPlace":"..."
}</pre>
    </td>
    <td width = "400">
      <pre lang="js">
[
    “...”,
    “...”,
    “...”
] - array of ids</pre>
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
    <td width = "250"><h2>/achieve/interview</h2></td>
    <td width = "100">POST</td>
    <td width = "450">add points for interview</td>
  </tr>
</table>

<table>
  <tr>  
    <th width = "400">request</th>
    <th width = "400">response</th>
  </tr>
  <tr>
    <td>
      <pre lang="js">
{
  "from":"...",
  "description":"..."
}     </pre>
    </td>
    <td>
      <pre lang="js">
[
    “...”
] - array of ids</pre>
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
    <td width = "250"><h2>/achieve/welcome</h2></td>
    <td width = "100">POST</td>
    <td width = "450">add points to new user</td>
  </tr>
</table>

<table>
  <tr>  
    <th width = "400">request</th>
    <th width = "400">response</th>
  </tr>
  <tr>
    <td>
      <pre lang="js">
{
  "from":"...",
  "to":"..."
}     </pre>
    </td>
    <td>
      <pre lang="js">
[
    “...”
] - array of ids 
      </pre>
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
    <td width = "250"><h2>/achieve/keepers/thanks</h2></td>
    <td width = "100">POST</td>
    <td width = "450">add points to active keepers</td>
  </tr>
</table>

<table>
  <tr>  
    <th width = "400">request</th>
    <th width = "400">response</th>
  </tr>
  <tr>
    <td></td>
    <td>
      <pre lang="js">
[
    “...”
] - array of ids 
      </pre>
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
  "toIds":["...", "..."]
}  
      </pre>
    </td>
    <td width = "400">
      <pre lang="js">
[
  { “user”: “...”,
    “details”: 
      [ 
        { “id”: “...”,
          “from”: “...”,
          “to”: “...”,
          “sendDate”: ...,
          “point”: ...., 
          “description”: “...”,
          “type”: “...” 
        }
        ...
      ]
  },
  { “user”: “...”,
    “details”: 
      [
        {}...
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
    "to": "...",
    "point": ...
  },
  {
    "to": "...",
    "point": ...
  }
]</pre>
    </td>
  </tr>
</table>
