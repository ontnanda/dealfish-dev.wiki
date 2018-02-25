
### 1. install Apache, PHP 7.1 and MySQL on CentOS 

```
rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY*
yum -y install epel-release
yum -y install mariadb-server mariadb

systemctl start mariadb.service
systemctl enable mariadb.service
```


set password

```
mysql_secure_installation
```


install apache


```
yum -y install httpd
systemctl start httpd.service
systemctl enable httpd.service
firewall-cmd --permanent --zone=public --add-service=http 
firewall-cmd --permanent --zone=public --add-service=https
firewall-cmd --reload
```


install php


```
rpm -Uvh http://rpms.remirepo.net/enterprise/remi-release-7.rpm
yum -y install yum-utils
yum update
yum-config-manager --enable remi-php71
yum -y install php php-opcache
yum -y install php-mysqlnd php-pdo
yum -y install php-gd php-ldap php-odbc php-pear php-xml php-xmlrpc php-mbstring php-soap curl curl-devel
systemctl restart httpd.service

```

### 2. install python

```
yum install gcc openssl-devel bzip2-devel

cd /usr/src
yum install -y centos-release-SCL
yum install -y python27
```

Install PIP

```
curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py"
python get-pip.py
```

install virtualenv

`pip install virtualenv`


### 3. fix ckan code
