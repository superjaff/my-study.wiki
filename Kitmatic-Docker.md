* How to login Kitmatic Docker via ssh?

  Login via ssh as **docker** user with **tcuser** password. Then just run **sudo su root**.
* How to export & import a docker image?
```
$ docker save kitematic/hello-world-nginx:latest | gzip -c > hello-world-nginx.tgz
$ docker load < hello-world-nginx.tgz
```
***
Reference List:
* [mysql](https://hub.docker.com/r/library/mysql/)
* [phpmyadmin/phpmyadmin](https://hub.docker.com/r/phpmyadmin/phpmyadmin/)
* [sameersbn/docker-redis](https://github.com/sameersbn/docker-redis)
* [redmine](https://hub.docker.com/r/library/redmine/)
* [sameersbn/docker-gitlab](https://github.com/sameersbn/docker-gitlab)


