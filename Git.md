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
* How to fix git patch error?

Fix conflict
```
$ git apply PATCH --reject
$ edit edit edit
$ git add FIXED_FILES
$ git am --resolved
```
or
```
$ git am -3 PATCH
$ git mergetool
$ git add FIXED_FILES
$ git am --resolved
```
Abort patch
```
$ git am --abort
```
Remove rebase-apply
```
$rm -rf .git/rebase-apply
```
***
Reference List:
* [How to set up a GIT repository locally?](https://linuxprograms.wordpress.com/2010/05/10/how-to-set-up-a-git-repository-locally/)
* [It looks like git-am is in progress. Cannot rebase.](http://lamb-mei.com/550/git-git-am-%E6%9B%B4%E6%96%B0%E9%8C%AF%E8%AA%A4%E8%99%95%E7%90%86%E6%96%B9%E5%BC%8F/)