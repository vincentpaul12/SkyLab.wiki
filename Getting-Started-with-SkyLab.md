
##Clone git repository
* git clone https://github.com/vincentpaul12/SkyLab.git

## Install Apache Web Server
* sudo apt-get install apache2 

## Install mod_wsgi to apache
* http://modwsgi.readthedocs.io/en/develop/user-guides/quick-installation-guide.html
* Failing to configure apache with SkyLab will result to file serving error 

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
* sudo apt-get update
* sudo apt-get install python-pip python-dev libssl-dev lib-ffidev
* sudo apt-get install libapache2-mod-xsendfile
* sudo a2enmod xsendfile
* [Reference: Guide to install xsendfile](http://serverfault.com/questions/113760/whats-the-cleanest-way-to-get-mod-xsendfile-installed-on-debian-lenny)

##Install Django within a Virtual Environment
* sudo pip install virtualenv

###Go to base directory
* cd SkyLab


###Start  a virtual environment
* virtualenv virtenv
* source virtenv/bin/activate

###Install django and other dependencies via pip 
* pip install django django-crispy-forms pika requests[security] django-allauth django-sendfile
* pip install mysqlclient (not yet required)

###Migrate the Database
* cd SkyLab/mysite
* python manage.py makemigrations
* python manage.py migrate

##Test SkyLab
* python manage.py runserver (ip:port)
* by default server is hosted at 127.0.0.1:8000

###Register an account
* go to (ip:port)/skylab/auth/register
* email confirmation link is printed at the terminal where you run the django server
* go to the link 
* account now confirmed
* login at (ip:port)/skylab/auth/login

###Create MPI Cluster
* go to (ip:port)/skylab/create-mpi-cluster
* input desired cluster name and cluster size
* click create
* you can now use this cluster with p2c-tools

###Use Gamess
* go to (ip:port)/skylab/use-gamess
* upload input file
* click execute
* you will be then redirected to the page containing the status of the activity
* as of current implementation, you will be needing to refresh the page manually to see changes in the status

* file links would be invalid if project is not served using Apache (to follow)
* see conf folder for a sample of how apache config file should look like



Sources:
https://www.digitalocean.com/community/tutorials/how-to-use-mysql-or-mariadb-with-your-django-application-on-ubuntu-14-04
***
