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
<td>firstname</td>
<td>string</td>
<td>not null</td>
</tr>

<tr>
<td>lastname</td>
<td>string</td>
<td>not null</td>
</tr>

<tr>
<td>zipcode</td>
<td>integer</td>
<td>not null</td>
</tr>

<tr>
<td>date</td>
<td>integer</td>
<td>not null, optional</td>
</tr>

<tr>
<td>month</td>
<td>integer</td>
<td>not null, optional</td>
</tr>

<tr>
<td>month</td>
<td>integer</td>
<td>not null, optional</td>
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
<th colspan = 3> Business </th>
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
<td>business_name</td>
<td>string</td>
<td>unique, not null</td>
</tr>

<tr>
<td>full_address</td>
<td>string</td>
<td>not null</td>
</tr>
<tr>
<td>latitude</td>
<td>float</td>
<td>not null</td>
</tr>

<tr>
<td>longitude</td>
<td>float</td>
<td>not null</td>
</tr>

<tr>
<td>phone_number</td>
<td>string</td>
<td>not null</td>
</tr>

<tr>
<td>website</td>
<td>string</td>
<td>not null</td>
</tr>

<tr>
<td>category</td>
<td>string</td>
<td>not null</td>
</tr>

</table>
<br>
<ul>
<li>use google map api on latitude & longitude</li>
</ul>
<hr> 


<table>
<tr>
<th colspan = 3> Hour </th>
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
<td>business_id</td>
<td>integer</td>
<td>not null, foreign_key</td>
</tr>

<tr>
<td>day</td>
<td>integer</td>
<td>not null</td>
</tr>

<tr>
<td>open_hours</td>
<td>integer</td>
<td>not null</td>
</tr>

<tr>
<td>close_hours</td>
<td>integer</td>
<td>not null</td>
</tr>

</table>
<br>
<ul>
<li>index on business_id</li>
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
<td>business_id</td>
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
<li>index on business_id</li>
</ul>
<hr> 

<table>
<tr>
<th colspan = 3> Image </th>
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
<td>image_url</td>
<td>string</td>
<td>not null</td>
</tr>

<tr>
<td>business_id</td>
<td>integer</td>
<td>foreign key, indexed, not null</td>
</tr>

</table>

<br>
<ul>
<li>index on business_id</li>
</ul>
<hr> 
