After every new version it is required to tag github as following:

````
$ cd ~/projects/upgrade-ux
$ ls
LICENSE    README.md  etc        opt        packaging  var
$ git pull
Already up-to-date.
$ git tag -a 1.0 -m "upgrade-ux release 1.0"
$ git push --tags
Counting objects: 1, done.
Writing objects: 100% (1/1), 173 bytes, done.
Total 1 (delta 0), reused 0 (delta 0)
To git@github.com:gdha/upgrade-ux.git
 * [new tag]         1.0 -> 1.0
````

To display the current set of tags use the command:
````
$ git tag
````