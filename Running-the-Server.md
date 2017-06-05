# How to start the server

### Installations:
(For Debian based systems)

Clone the git [repo](https://github.com/eYSIP-2017/eYSIP-2017_Development_of_Web_Interface_for_GH_Farm_Produce/), unzip it and open a terminal in the `/django` directory.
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
Type `[host]:[port]` into your web browser and the website should be running.

### Notes

* While installing mysql-server you will be asked to set password, set it to "12345" or change the username and password in the `settings.py` file.

* To run the server you need to install `mysqlclient` as MySQLdb does not support python3. 