Due to LANraragi being an old-fashioned CGI web application at its core, updating is deceptively easy :  

# _just replace all the files bro_  

Getting all the files from the latest release and pasting them in the directory of the application should give you a painless update 95% of the time.  

_But I'm using vagrant/docker, how do I do that ?_  
Opening up a console on your installation should allow you to replace the files.  

**For Vagrant users :**  
Get into the directory of your vagrant setup, and execute
```
vagrant ssh
```


**For Docker users :**
```
docker run -e CONTAINER=lanraragi -e AUTH_MECHANISM=noAuth --name lanraragi_ssh -p 2222:22  --rm -v /var/run/docker.sock:/var/run/docker.sock jeroenpeeters/docker-ssh
```
And then just SSH to localhost:2222 as root user.  
  
  
If the update isn't as painless as planned, consider backing up the database and reinstalling from scratch.  
_eyyo what can i say at least that works every time_