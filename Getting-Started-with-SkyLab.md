#Tested to run on: Ubuntu 14.04, Python 2.7.6+

### If you are serving from p2c instance
* `sudo nano /etc/apt/sources.list`

Replace url in.archive.ubuntu.com and security.ubuntu.com with old-releases.ubuntu.com

### Update 
* `sudo apt-get update && sudo apt-get upgrade -y`

##Download Skylab
* `wget https://github.com/vincentpaul12/SkyLab/archive/master.zip`
* `sudo apt-get install unzip (if not unzip is not present)`
* `unzip master.zip`



##Install prerequisites
* `sudo apt-get install python-pip python-dev libssl-dev libffi-dev`

##Install Django within a Virtual Environment

###Get Python 2.7.12 version *optional
* `sudo apt-get install build-essential checkinstall`
* `sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev`
* `cd /tmp`
* `wget https://www.python.org/ftp/python/2.7.12/Python-2.7.12.tgz`
* `tar xzf Python-2.7.12.tgz`
* `cd Python-2.7.12`
* `./configure --enable-unicode=ucs4`
* `make`
* `sudo make altinstall`



Source: [How to Install Python 2.7.12 on Ubuntu & LinuxMint ](http://tecadmin.net/install-python-2-7-on-ubuntu-and-linuxmint/)


###Setup a virtual environment
* `sudo pip install virtualenv`
* `cd SkyLab`
* `virtualenv virtenv` or if you followed, latest Python build instructions above, `virtualenv --python=/usr/local/bin/python2.7 virtenv`  
* `source virtenv/bin/activate`

###Install django and other dependencies via pip 
* `pip install django django-crispy-forms django-allauth django-sendfile djangoajax django-multiupload spur urllib3`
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

### Create admin user

You will have to select a username, provide an email address, and choose and confirm a password.

* `python manage.py createsuperuser` 

### Collect referenced static files to SkyLab/mysite/static
* `python manage.py collectstatic `

### Edit settings.py (mysite/mysite/settings.py)
* Added .xip.io address to ALLOWED_HOSTS `ALLOWED_HOSTS=['10.0.xxx.xxx.xip.io']`

## Setup django-allauth

### Create google credentials for web app
* Go to [https://console.developers.google.com](https://console.developers.google.com)
* Click Credentials > Create Credentials > OAuth Client ID
* Select Web Application and fill in the name of your app
* Add login redirect URIs: http://127.0.0.1:8000/skylab/accounts/google/login/callback/

(Note: Public IP is not allowed as host. Workaround: http://192.168.2.1.xip.io for 192.168.2.1 host.)

* Click create , take note of client id and secret key


### Attach created credentials to django app
* Login created admin account at <domain>/admin
* Click Social Applications > Add Social Applications
* Provider: Google, Client id: <your client id>, Secret key: <your secret key>, Sites: www.example.com
* Save

[django-allauth google provider documentation](http://django-allauth.readthedocs.io/en/latest/providers.html#google)

## Install Apache Web Server
* `sudo apt-get install apache2 apache2-dev`

## Install mod_wsgi ,mod_xsendfile and mod_rewrite to apache

Failing to configure apache with SkyLab will result to file serving error

* `sudo apt-get install libapache2-mod-xsendfile libapache2-mod-wsgi`
* ``sudo a2enmod rewrite

## Configure virtualhosts for skylab and local jsmol server

### setup .conf files for SkyLab server and JSmol server
refer to [SkyLab sample conf](https://github.com/vincentpaul12/SkyLab/blob/master/mysite/conf/skylab.localhost.conf)


refer to [JSmol sample conf](https://github.com/vincentpaul12/SkyLab/blob/master/mysite/conf/jsmol.localhost.conf)
* `cd /var/www`
* `sudo mkdir -p jsmol.webserver/html` (create DocumentRoot in virtual hosts file)

Download jsmol

* `sudo mv jsmol /var/www/jsmol.webserver/html`

Enable websites
* `sudo a2ensite <skylab_conf_file>.conf`
*  `sudo a2ensite <jsmol_conf_file>.conf`
* `sudo service apache2 restart`

### Fix log config
Edit with current absolute path [SkyLab log config](https://github.com/vincentpaul12/SkyLab/blob/master/mysite/skylab/logs/skylab_log_config.json)

### Fix permissions before running Django
* `cd <dir containing SkyLab>`
* `sudo chmod -R 755 SkyLab/ `
* `sudo chown -R www-data:www-data  SkyLab/`
* `sudo service apache2 restart`

[Guide to install mod_wsgi with Django](https://www.digitalocean.com/community/tutorials/how-to-serve-django-applications-with-apache-and-mod_wsgi-on-ubuntu-14-04)

[Reference: Guide to install xsendfile](http://serverfault.com/questions/113760/whats-the-cleanest-way-to-get-mod-xsendfile-installed-on-debian-lenny)

* file links would be invalid if project is not served using Apache (to follow)
* see conf folder for a sample of how apache config file should look like



Sources:
https://www.digitalocean.com/community/tutorials/how-to-use-mysql-or-mariadb-with-your-django-application-on-ubuntu-14-04
***
