* How to start a docker container as daemon process?
```
$ docker run --name <name> -d <image> /bin/sh -c "while true; do ping 8.8.8.8; done"
$ docker exec -it <name> /bin/bash
```
* List all docker images
```
$ sudo docker images
```
* Search docker images
```
$ sudo docker search [KEYWORD]
```
* Delete image
```
$ sudo docker rmi <image-id>
$ sudo docker rmi -f <image-id>
$ sudo docker rmi <image-name>:<tag>
$ sudo docker rmi $(docker images -q)                    # Delete all images
$ sudo docker rmi $(docker images -f dangling=true -q)   # Delete dangling images
```
* Pull an image
```
$ sudo docker pull NAME[:TAG]
```
* Import & export docker container.
```
$ sudo docker export <container-id> > export.tar
$ cat export.tar | sudo docker import - <image-name>:<tag>
```
* Save & load docker image.
```
$ sudo docker save -o image.tar <image-name>:<tag>
$ sudo docker load --input image.tar
```
* How can I find docker image with specific tag in docker registry in docker command line?
```
#!/bin/sh
#
# Simple script (docker-show-repo-tags.sh) that will display docker repository tags.
#
# Usage:
#   $ docker-show-repo-tags.sh ubuntu centos
for Repo in $* ; do
  curl -s -S "https://registry.hub.docker.com/v2/repositories/library/$Repo/tags/" | \
    sed -e 's/,/,\n/g' -e 's/\[/\[\n/g' | \
    grep '"name"' | \
    awk -F\" '{print $4;}' | \
    sort -fu | \
    sed -e "s/^/${Repo}:/"
done
```
* Manage Docker as a non-root user
```
$ sudo groupadd docker            # optional: the docker group if it doesn't already exist
$ sudo gpasswd -a $USER docker    # needs to log out/in to activate the changes to groups
```
* Using Volumes with Docker can Cause Problems with SELinux
```
$ docker run -it -v <host/to/path>:<container/to/path>:z <image> /bin/bash
```
***
Reference List:
* [Docker —— 從入門到實踐](https://philipzheng.gitbooks.io/docker_practice/content/)
* [HariSekhon/pytools](https://github.com/HariSekhon/pytools)
* [Docker tips](https://coderwall.com/p/hos1va/docker-tips)
* [Using Volumes with Docker can Cause Problems with SELinux](http://www.projectatomic.io/blog/2015/06/using-volumes-with-docker-can-cause-problems-with-selinux/)