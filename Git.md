* How to set up a GIT repository locally?
```
$ sudo adduser git
$ su git
$ cd ~
$ mkdir MyProject
$ cd MyProject
$ git --bare init
$ exit
$ mkdir MyProject
$ cd MyProject
$ git init
$ touch README
$ git add README
$ git commit -m "Adding README file" README
$ git remote add origin git@localhost:MyProject
$ git push origin master
```
***
Reference List:
* [How to set up a GIT repository locally?](https://linuxprograms.wordpress.com/2010/05/10/how-to-set-up-a-git-repository-locally/)