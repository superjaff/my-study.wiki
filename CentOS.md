* yum
```
$ yum update -y               #update packages
$ yum install [PACKAGE_NAME]
$ yum check-update
$ yum remove [PACKAGE_NAME]

$ yum provides [PACKAGE_NAME]
$ yum search [KEYWORD]
```
* Docker
    1. Install Docker
    ```
    $ sudo yum install docker 
    $ sudo yum install docker --disablerepo=extras # optional: without CentOS-Extras
    $ sudo service docker start
    $ sudo chkconfig docker on

    $ sudo systemctl start docker
    $ sudo systemctl enable docker
    ```
    2. 
***
Reference List:
* [CentOS 系列安裝 Docker](https://philipzheng.gitbooks.io/docker_practice/content/install/centos.html)
