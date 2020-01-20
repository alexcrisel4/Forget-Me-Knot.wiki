## Users
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Column Name</b></th>
    <th class="tg-yw4l"><b>Datatype</b></th>
    <th class="tg-yw4l"><b>Details</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null, primary_key</td>
  </tr>
  <tr>
    <td class="tg-yw4l">username</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">not_null, indexed, unique</td>
  </tr>
 <tr>
    <td class="tg-yw4l">email</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">not_null, indexed, unique</td>
  </tr>
 <tr>
    <td class="tg-yw4l">user_type</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
 <tr>
    <td class="tg-yw4l">password_digest</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
 <tr>
    <td class="tg-yw4l">session_token</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">not_null, indexed, unique</td>
  </tr>
<tr>
    <td class="tg-yw4l">created_at</td>
    <td class="tg-yw4l">datetime</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
<tr>
    <td class="tg-yw4l">updated_at</td>
    <td class="tg-yw4l">datetime</td>
    <td class="tg-yw4l">not_null</td>
  </tr>


</table>

* index on username, unique: true
* index on email, unique: true 
* index on session_token, unique: true

## Notes
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Column Name</b></th>
    <th class="tg-yw4l"><b>Datatype</b></th>
    <th class="tg-yw4l"><b>Details</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">id</td>
     <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null, primary_key</td>
  </tr> <tr>
    <td class="tg-yw4l">author_id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
 <tr>
    <td class="tg-yw4l">body</td>
    <td class="tg-yw4l">text</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
<tr>
    <td class="tg-yw4l">reminder</td>
    <td class="tg-yw4l">boolean</td>
    <td class="tg-yw4l">default false</td>
  </tr>
<tr>
    <td class="tg-yw4l">title</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l"></td>
  </tr>
 <tr>
    <td class="tg-yw4l">label</td>
    <td class="tg-yw4l">boolean</td>
    <td class="tg-yw4l">default false</td>
  </tr>
 * author_id references users
<table/>

## Reminders

<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Column Name</b></th>
    <th class="tg-yw4l"><b>Datatype</b></th>
    <th class="tg-yw4l"><b>Details</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null, primary_key</td>
  </tr>
 <tr>
    <td class="tg-yw4l">note_id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null, foreign_key</td>
  </tr>
 <tr>
    <td class="tg-yw4l">time</td>
    <td class="tg-yw4l">date</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
<table/>

## Labels

<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Column Name</b></th>
    <th class="tg-yw4l"><b>Datatype</b></th>
    <th class="tg-yw4l"><b>Details</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null, primary_key</td>
  </tr>
 <tr>
    <td class="tg-yw4l">note_id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null, foreign_key</td>
  </tr>
 <tr>
    <td class="tg-yw4l">label</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">not_null</td>
  </tr>

 
<table/>



