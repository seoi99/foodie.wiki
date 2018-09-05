<table>
<tr>
<th colspan = 3> User </th>
</tr>

<tr>
<td><strong>column name</strong></td>
<td><strong>data type</strong></td>
<td><strong>details</strong></td>
</tr>

<tr>
<td>Id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>


<tr>
<td>username</td>
<td>string</td>
<td>unique, indexed, not null</td>
</tr>

<tr>
<td>password_digest</td>
<td>string</td>
<td>not null</td>
</tr>

<tr>
<td>session_token</td>
<td>string</td>
<td>unique, indexed, not null</td>
</tr>

<tr>
<td>business_owner</td>
<td>boolean</td>
<td>not null</td>
</tr>

</table>
<br>
<ul>
<li>index on username, unique: true</li>
<li>index on session_token, unique: true</li>
</ul>
<hr> 


<table>
<tr>
<th colspan = 3> Restaurant </th>
</tr>

<tr>
<td><strong>column name</strong></td>
<td><strong>data type</strong></td>
<td><strong>details</strong></td>
</tr>

<tr>
<td>Id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>

<tr>
<td>owner_id</td>
<td>integer</td>
<td>foreign key, indexed, not null</td>
</tr>

<tr>
<td>restaurant_name</td>
<td>string</td>
<td>unique, not null</td>
</tr>

<tr>
<td>img_url</td>
<td>string</td>
<td>not null</td>
</tr>

<tr>
<td>address</td>
<td>string</td>
<td>not null</td>
</tr>

<tr>
<td>phone_number</td>
<td>string</td>
<td>not null</td>
</tr>

</table>
<br>
<ul>
<li>index on owner_id</li>
</ul>
<hr> 





<table>
<tr>
<th colspan = 3> Review </th>
</tr>

<tr>
<td><strong>column name</strong></td>
<td><strong>data type</strong></td>
<td><strong>details</strong></td>
</tr>

<tr>
<td>Id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>

<tr>
<td>user_id</td>
<td>integer</td>
<td>foreign key, indexed, not null</td>
</tr>

<tr>
<td>restaurant_id</td>
<td>integer</td>
<td>foreign key, indexed, not null</td>
</tr>

<tr>
<td>Body</td>
<td>string</td>
<td>not null</td>
</tr>

<tr>
<td>Rating</td>
<td>integer</td>
<td>not null</td>
</tr>
</table>

<br>
<ul>
<li>index on user_id</li>
<li>index on restaurant_id</li>
</ul>
<hr> 

