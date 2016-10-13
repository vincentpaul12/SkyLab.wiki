#Tested to run on: Ubuntu 14.04, Python 2.7

### Update 
* `sudo apt-get update && sudo apt-get upgrade -y`

##Download Skylab
* `git clone https://github.com/vincentpaul12/SkyLab.git`

or

* `wget https://github.com/vincentpaul12/SkyLab/archive/master.zip`
* `sudo apt-get install unzip (if not unzip is not present)`
* `unzip master.zip`



##Install prerequisites
* `sudo apt-get install python-pip python-dev libssl-dev libffi-dev`

##Install Django within a Virtual Environment


###Setup a virtual environment
* `sudo pip install virtualenv`
* `cd SkyLab`
* `virtualenv virtenv`
* `source virtenv/bin/activate`

###Install django and other dependencies via pip 
* `pip install django django-crispy-forms django-allauth django-sendfile djangoajax django-multiupload spur`
* `pip install mysqlclient` (not yet required)

***
## Install MariaDB (Not yet required)
* `sudo apt-get install  mariadb-server libmariadbclient-dev `
* `sudo mysql_secure_installation `

### Create database user (Not yet required)
* `mysql -u<username> root -p<password> `
* `CREATE DATABASE skylab CHARACTER SET UTF8; `
* `CREATE USER <myprojectuser>@localhost IDENTIFIED BY '<myprojectuserpassword>'; `
* `GRANT ALL PRIVILEGES ON skylab.* TO <myprojectuser>@localhost; `
* `FLUSH PRIVILEGES; `
* `exit `

***

###Migrate the Database
* `cd SkyLab/mysite`
* `python manage.py makemigrations`
* `python manage.py migrate`

### Create admin user (required if DBMS used is mysql)

You will have to select a username, provide an email address, and choose and confirm a password.

* `python manage.py createsuperuser` 

### Collect referenced static files to SkyLab/mysite/static
* `python manage.py collectstatic `

## Install Apache Web Server
* `sudo apt-get install apache2 apache2-dev`

## Install mod_wsgi and mod_xsendfile to apache

Failing to configure apache with SkyLab will result to file serving error

* `sudo apt-get install libapache2-mod-xsendfile libapache2-mod-wsgi`
* `sudo a2enmod xsendfile`
* `sudo service apache2 restart`

[Guide to install mod_wsgi with Django](https://www.digitalocean.com/community/tutorials/how-to-serve-django-applications-with-apache-and-mod_wsgi-on-ubuntu-14-04)

[Reference: Guide to install xsendfile](http://serverfault.com/questions/113760/whats-the-cleanest-way-to-get-mod-xsendfile-installed-on-debian-lenny)

* file links would be invalid if project is not served using Apache (to follow)
* see conf folder for a sample of how apache config file should look like



Sources:
https://www.digitalocean.com/community/tutorials/how-to-use-mysql-or-mariadb-with-your-django-application-on-ubuntu-14-04
***
