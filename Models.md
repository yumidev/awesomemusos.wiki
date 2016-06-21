User has many songs

	name: text
	email: text
	password_digest: text
image: txt
A project  belongs to many users
A user has many tracks through songs

Project

Project has many songs
Name: text
Description: text 
User_id: 
Song_id
date
A song
	songNotes  = notes = [
[0,6],
[2,6]
]
name
date
project_id [foreign]
user_id [through projects  - foreign]

	
A song belongs to a project. 
A song belongs to a user through projects
Function for playing the music 
var playNote function DONE 


var record song function – SEND IT TO THE DATABASE


play song  function – GET FROM THE DATABASE AND PLAY THE NOTES IN THE ARRAY

play project function 

