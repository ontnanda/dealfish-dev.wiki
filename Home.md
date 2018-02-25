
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

install python mssql driver 
[Mssql server install guid](https://docs.microsoft.com/en-us/sql/connect/python/pyodbc/python-sql-driver-pyodbc)
### 3. install code
upload code ไปที่ /var/www/html
inport mysql database

แก้ไฟล์ /var/www/html/batch/config.ini

```
[DRR_SITE]
datasource_type=mssql     
base_url='http://164.115.42.74:9000/'  //แก้ชื่อของ url ของ site
ckan_url='http://164.115.42.68'    // url ของ ckan
ckan_url_php='http://164.115.42.68'  // url ของ api ckan
ckan_url_api_search_by_id='/api/action/package_search?q=&fq=id:'   
ckan_url_post = ':3000/dataset'  // path ของ api ที่ใช้ยิเข้าไปที่ ckan

mssql_conf = 'DRIVER={ODBC Driver 13 for SQL Server};SERVER=164.115.42.71;PORT=1433;UID=sa;DATABASE=MICT_VEC;PWD=qwER1234!@#$'   // config sql server ใช้กับ python
mssql_conf_php = 'sqlsrv:server=164.115.42.71;database=MICT_VEC' // config sql server ใช้กับ php
mssql_conf_php_username = 'sa'  // username sql server ใช้กับ php
mssql_conf_php_password = 'qwER1234!@#$' // password sql server ใช้กับ php
mssql_conf_php_db = 'MICT_VEC' // database name sql server ใช้กับ php

header_logo = 'ckan-logo.png'

[DRR_SITE.MYSQL]
host='localhost'  // host ของ mysql ไว้เก็บ config 
user='root' // user name 
password='password'  // password
db='big_data'  // database
```
 
