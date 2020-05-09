Alpine Linux doesn't seem to be running /etc/profile by default to load the path variables.\
To fix the issue, add
`source /etc/profile
`
into ~/.profile 


reference:
https://stackoverflow.com/questions/38024160/how-to-get-etc-profile-to-run-automatically-in-alpine-docker
