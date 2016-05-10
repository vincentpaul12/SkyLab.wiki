
##Clone git repository
* git clone https://github.com/vincentpaul12/SkyLab.git

## Install Apache Web Server
* sudo apt-get install apache2 

## Install mod_wsgi to apache
http://modwsgi.readthedocs.io/en/develop/user-guides/quick-installation-guide.html

## Install RabbitMQ
https://www.rabbitmq.com/install-debian.html

***
## Install MariaDB (Not yet required)
* sudo apt-get update 
* sudo apt-get install pip 
* sudo apt-get install  mariadb-server libmariadbclient-dev 
* sudo mysql_secure_installation 

### Create database user (Not yet required)
* mysql -u<username> root -p<password> 
* CREATE DATABASE skylab CHARACTER SET UTF8; 
* CREATE USER <myprojectuser>@localhost IDENTIFIED BY '<myprojectuserpassword>'; 
* GRANT ALL PRIVILEGES ON skylab.* TO <myprojectuser>@localhost; 
* FLUSH PRIVILEGES; 
* exit 

***

##Install prerequisites
* sudo apt-get install python-pip python-dev libssl-dev lib-ffidev



##Install Django within a Virtual Environment
* sudo pip install virtualenv

###Go to base directory
* cd SkyLab


###Start  a virtual environment
* virtualenv virtenv
* source virtenv/bin/activate

###Install django and other dependencies via pip 
* pip install django django-registration django-crispy-forms pika requests[security]
* pip install mysqlclient (not yet required)

###Migrate the Database
* cd SkyLab/mysite
* python manage.py makemigrations
* python manage.py migrate

##Test SkyLab
* python manage.py runserver (ip:port)
* by default server is hosted at 127.0.0.1:8000


Sources:
https://www.digitalocean.com/community/tutorials/how-to-use-mysql-or-mariadb-with-your-django-application-on-ubuntu-14-04
***
