Release via a tag on github:
https://help.github.com/articles/creating-releases/

http://scribu.net/blog/deploying-from-git-to-svn.html?replytocom=5231

# svn addremove

svn stat | awk '/^\?/ {print $2}' | xargs svn add > /dev/null 2>&1

svn stat | awk '/^\!/ {print $2}' | xargs svn rm --force

Migrate the code to wp.org... new tag and trunk can go in the same commit