`In the spirit of more spoon feeding -` 
### How do I check my smokeping/web server ACLs?

Try adding the path to your smokeping config in this shell script to review ACL/permissions - [smokeperms.sh](https://gist.github.com/Strykar/0d6666520a481d777c7fc0969841c86c)

This is what correct ACLs on a FreeBSD system look like assuming smokeping runs as user `smokeping` and my webserver runs as user `www`:
```
$ ./smokeperms.sh
# file: /usr/local/www/nginx/smokeping/cache
# owner: smokeping
# group: www
user::rwx
group::r-x
other::r-x
# file: /usr/local/www/nginx/smokeping/data
# owner: smokeping
# group: www
user::rwx
group::r-x
other::r-x
# file: /usr/local/var/smokeping
# owner: smokeping
# group: smokeping
user::rwx
group::r-x
other::r-x
```