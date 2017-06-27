# How to start the server

### Installations:
(For Debian based systems)

Clone the git [repository](https://github.com/eYSIP-2017/eYSIP-2017_Development_of_Web_Interface_for_GH_Farm_Produce/archive/master.zip), unzip it and open the folder. Now open a terminal in the `/django` directory and run the following commands.
```
$ sudo apt-get install python3 python3-pip python3-venv mysql-server
$ python3 -m venv /path/to/new/virtual/environment
$ source /path/to/new/virtual/environment
$ pip3 install -r requirements.txt
$ python3 manage.py migrate 
```

After the above installation, To start the server you only need to open a terminal in the directory and enter

```
$ python3 manage.py runserver [host]:[port]
```
You will have to add `[host]` into ALLOWED_HOSTS list in `django/ghfarm/settings.py` file.

Type `[host]:[port]` into your web browser and the website should be running.


#### _Notes_: 

* While installing mysql-server you will be asked to set password(for the "root" user), set it to "12345" or change the username and password in the `/django/ghfarm/settings.py` file.

* To run the server you need to install `mysqlclient` as `MySQLdb` does not support python3. It is already included in the requirements.txt 

* For certain [reasons](https://docs.djangoproject.com/en/1.11/topics/migrations/#mysql) `python3 manage.py migrate` might not work as intended and might give a database does not exist error. In that case you need to source the database included in the `/database` directory.
Open up a terminal in the `/database` directory and enter
```
$ mysql -u [USER] -p
# Instead of [USER] type in your username. For our project we had it set to "root"
# Enter your password. For our project we had it set to "12345"
# your terminal prompt should change `mysql>` as shown below
mysql> create database ghfarm;
mysql> use ghfarm;
mysql> source database.sql;
mysql> exit;
$ cd ../django/
# change current directory to [project]/django/
$ python3 manage.py migrate --fake
```