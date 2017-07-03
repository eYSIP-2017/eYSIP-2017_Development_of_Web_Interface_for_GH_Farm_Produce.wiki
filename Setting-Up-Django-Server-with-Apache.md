### Steps to deploy Django on Apache.

1. Setup the development server as shown [here](https://github.com/eYSIP-2017/eYSIP-2017_Development_of_Web_Interface_for_GH_Farm_Produce/wiki/Running-the-Server).

2. Install Apache
```
sudo apt-get install apache2 libapache2-mod-wsgi-py3
```
3. Configure Apache
```
# Open the terminal in directory where you unziped this repo.
sudo chown www-data:www-data django/
sudo vi /etc/apache2/sites-enabled/000-default.conf
```
Then add the following lines to the file:
(Replace `/path/to/repo/` with path to directory where you unzipped this repo.)
```
<VirtualHost *:80>
    WSGIScriptAlias / /home/path/to/repo/django/ghfarm/wsgi.py
    <Directory "/home/path/to/repo/django/ghfarm/">
      Require all granted
    </Directory>
</VirtualHost>
```

## INCOMPLETE
