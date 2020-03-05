```sh

yum install httpd -y
systemctl start httpd.service
systemctl enable httpd.service
firewall-cmd --permanent --zone=public --add-service=http
firewall-cmd --permanent --zone=public --add-service=https
firewall-cmd --reload
cd /var/www/html/
vi test.html
ip addr
# look
ls -Z
# httpd_sys_content_t
# change root dir
mkdir /web
vi /etc/httpd/conf/httpd.conf
# DocumentRoot
# Directory
systemctl restart httpd.service
# Create new test in new dir
echo 'New document root' > /web/index.html
ls -Z
# default_t

cat /var/log/messages
sealert -l число


semanage fcontext -a -t httpd_sys_content_t "/web(/.*)?"
restorecon -Rv /web
ls -Z

getsebool -a | grep httpd

# vi /etc/httpd/conf.d/userdir.conf
# grep '^ *UserDir' /etc/httpd/conf.d/userdir.conf
# UserDir public_html
systemctl restart httpd.service
$ mkdir -/public_html
$ echo 'Home directories' > ~/public_html/index.html
# change perms
$ chmod 711 ~
# http://localhost/~user1/index.html
# getsebool -a | grep home
# setsebool -P httpd_enable_homedirs on
```

https://www.youtube.com/watch?v=eIF9sxJbWGw
