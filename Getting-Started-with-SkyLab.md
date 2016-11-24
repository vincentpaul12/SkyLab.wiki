#Tested to run on: Linux Mint 17.3 (Ubuntu 14.04 base), Linux Mint 18 (Ubuntu 16.04 base), Python 2.7.6+

## If you are using vcluster account on P2C
* Start instance with snapshot (skylab-14.04.working-7/11) (not latest, to update soon)
* Attach floating ip
* `ssh -oUserKnownHostsFile=/dev/null skylab@<floating_ip>`
* Take note of eth0 ip address in `ifconfig`
* `sudo nano /etc/apache2/sites-available/skylab.localhost.conf`
* Change ip to current eth0 ip (<VirtualHost 192.168.0.x:80>)


* Configure SkyLab/mysite/mysite/settings.py
`ALLOWED_HOSTS = ['<floating_ip>.xip.io']`
* `sudo service apache2 restart`
* You can now connect to SkyLab via <floating_ip>.xip.io

## Else: hosting on a computer inside the UPLB network

### Update 
* `sudo apt-get update && sudo apt-get upgrade -y`

##Download Skylab
* `sudo apt-get install git`
* `git clone https://github.com/vincentpaul12/SkyLab.git`


##Install prerequisites
* `sudo apt-get install python-pip python-dev libssl-dev libffi-dev`

## Install MariaDB 
* (For 14.04)`sudo apt-get install mariadb-server libmariadbclient-dev`
* (For 16.04) `sudo apt-get install mariadb-server mariadb-client`
* `sudo mysql_secure_installation `


### Create database user ()
* `mysql -u<root_username> -p<root_password> `
* `CREATE DATABASE skylab CHARACTER SET UTF8; `
* `CREATE USER <myprojectuser>@localhost IDENTIFIED BY '<myprojectuserpassword>'; `
* `GRANT ALL PRIVILEGES ON skylab.* TO <myprojectuser>@localhost; `
* `FLUSH PRIVILEGES; `
* `exit `

Source: [How to use MySQL with Django in Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-use-mysql-or-mariadb-with-your-django-application-on-ubuntu-14-04)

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






###Install Django and other dependencies via pip 
* `pip install mysqlclient django django-crispy-forms django-allauth django-sendfile djangoajax django-multiupload spur requests[security]`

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
* Add login redirect URIs: http://10.x.x.x.xip.io/skylab/accounts/google/login/callback/

(Note: Public IP is not allowed as host. Workaround: 10.x.x.x.xip.io for 10.x.x.x host.)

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
* see conf folder for a sample of how apache config file should look like

Download jsmol (This step assumes the default conf for serving files from localhost)
* Extract jsmol.zip (`unzip jsmol.zip`)
* `sudo mv jsmol /var/www/html/

Enable website
* `sudo a2ensite <skylab_conf_file>.conf`
* `sudo service apache2 restart`

### Fix log config
Edit with current absolute path [SkyLab log config](https://github.com/vincentpaul12/SkyLab/blob/master/mysite/skylab/logs/skylab_log_config.json)
* Change paths with appropriate absolute paths `<parent_dir>/Skylab/mysite/skylab/logs/<filename.log>`

### Fix permissions before running Django
* `cd <dir containing SkyLab>`
* `sudo chmod -R 755 SkyLab/ `
* `sudo chown -R www-data:www-data  SkyLab/`
* `sudo service apache2 restart`

[Guide to install mod_wsgi with Django](https://www.digitalocean.com/community/tutorials/how-to-serve-django-applications-with-apache-and-mod_wsgi-on-ubuntu-14-04)

[Reference: Guide to install xsendfile](http://serverfault.com/questions/113760/whats-the-cleanest-way-to-get-mod-xsendfile-installed-on-debian-lenny)










