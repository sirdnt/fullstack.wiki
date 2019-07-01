### Install mongodb
```bash
cd /etc/yum.repos.d/
sudo vi mongodb-org-4.0.repo
```
press `i` and enter repo info
```
[mongodb-org-4.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.0/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.0.asc
```
press `esc` and `wq!` to write file
install the package
```bash
sudo yum install -y mongodb-org
```
### Start Mongodb service
```bash
sudo service mongod start
```
ensure that MongoDB will start following a system reboot
```bash
sudo chkconfig mongod on
```
stop service
```bash
sudo service mongod stop
```
restart service
```bash
sudo service mongod restart
```
### Start using mongodb
```bash
mongod
```
if facing error Mongod complains that there is no /data/db folder fix by:
```bash
sudo mkdir -p /data/db
```