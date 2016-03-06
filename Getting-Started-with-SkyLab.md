
##Clone git repository
* git clone https://github.com/vincentpaul12/SkyLab.git

## Install Apache Web Server
* sudo apt-get install apache2 
***


## Install MariaDB 
* sudo apt-get update 
* sudo apt-get install pip 
* sudo apt-get install python-pip python-dev mariadb-server libmariadbclient-dev libssl-dev 
* sudo mysql_secure_installation 

### Create database user 
* mysql -u<username> root -p<password> 
* CREATE DATABASE skylab CHARACTER SET UTF8; 
* CREATE USER <myprojectuser>@localhost IDENTIFIED BY '<myprojectuserpassword>'; 
* GRANT ALL PRIVILEGES ON skylab.* TO <myprojectuser>@localhost; 
* FLUSH PRIVILEGES; 
* exit 

##Install Django within a Virtual Environment
* sudo pip install virtualenv

###Go to base directory
* cd SkyLab


###Start virtual environment
* source virtenv/bin/activate

###Install django via pip
* pip install django mysqlclient

###Install Django-registration 
pip install django-registration

###Install Django-registration
pip install django-crispy-forms

###Migrate the Database
* cd SkyLab
* python manage.py makemigrations
* python manage.py migrate

##Test SkyLab
* python manage.py runserver <ip:port>
* by default server is hosted at 127.0.0.1:8000


Sources:
https://www.digitalocean.com/community/tutorials/how-to-use-mysql-or-mariadb-with-your-django-application-on-ubuntu-14-04