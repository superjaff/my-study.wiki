* List all docker images
```
$ sudo docker images
```
* Search docker images
```
$ sudo docker search [KEYWORD]
```
* Pull an image
```
$ sudo docker pull NAME[:TAG]
```
* Manage Docker as a non-root user
```
$ sudo groupadd docker            # optional: the docker group if it doesn't already exist
$ sudo gpasswd -a $USER docker    # needs to log out/in to activate the changes to groups
```
***
Reference List:
* [Docker —— 從入門到實踐](https://philipzheng.gitbooks.io/docker_practice/content/)