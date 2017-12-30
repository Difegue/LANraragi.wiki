Getting all the files from the latest release and pasting them in the directory of the application should give you a painless update 95% of the time.  
Still, here are some steps/commands you can execute to make things easier.

## Updating a server on your local machine
```
rsync --exclude content -av [lanraragi_release_folder] [lanraragi_working_folder]
```
It doesn't really get any easier than this.

## Updating a remote server through SSH
From a LANraragi release folder, you can use npm to update a remote server:
```
npm run deploy [user]@[myserverip]:[remote_lanraragi_location]
```
This will automatically update the latest dependencies as well.

## Updating a Docker installation
You can open a ssh tunnel to your docker container using the following command:
```
docker run -e CONTAINER=lanraragi -e AUTH_MECHANISM=noAuth --name lanraragi_ssh -p 2222:22  --rm -v /var/run/docker.sock:/var/run/docker.sock jeroenpeeters/docker-ssh
```
Once this is done, you can use npm to deploy from the release folder:
```
npm run deploy root@localhost:2222:/var/www/lanraragi
```

## Updating a Vagrant installation
You can open a remote console on the Vagrant VM by using the command: 
```
vagrant ssh
```
  
If the update isn't as painless as planned, consider backing up the database and reinstalling from scratch.  
_eyyo what can i say at least that works every time_