Welcome to the TechPark_11 wiki!


Curl Command Notes
Curl Commands 
GET all users
 curl -H "Accept: application/json"  -u "crowd-client:inneco2.0" -X GET "http://10.255.233.200:8095/crowd/rest/usermanagement/latest/search?entity-type=user"

GET Groups

curl -H "Accept: application/json"  -u "crowd-client:inneco2.0" -X GET "http://10.255.233.200:8095/crowd/rest/usermanagement/latest/search?entity-type=group"

Get indivdual user

 curl -H "Accept: application/json"  -u "crowd-client:inneco2.0" -X GET "http://10.255.233.200:8095/crowd/rest/usermanagement/latest/user?username=jdudla"

POST

USER

curl -u crowd-client:inneco2.0 -X POST -H "Content-Type: application/json" "http://10.255.233.200:8095/crowd/rest/usermanagement/latest/user" -d '{
   "name" : "my_username",
   "first-name" : "My",
   "last-name" : "Username",
   "display-name" : "My Username",
   "email" : "user@example.test",
   "password" : {
      "value" : "my_password"
   },
   "active" : true
}'


POST 
Create new group

curl -u crowd-client:inneco2.0 -X POST -H "Content-Type: application/json" -H "Accept: application/json"  "http://10.255.233.200:8095/crowd/rest/usermanagement/latest/group" --verbose -d '
{
   "name" : "groupname",
   "type" : "GROUP",
   "description" : "Group Description",
   "active" : true
}'


Use Crowd Query Language
https://developer.atlassian.com/display/CROWDDEV/Crowd+REST+Resources