# How to start the server

### Installations:
(For Debian based systems)
```
$ sudo apt-get install python3 mysql-server libmysqlclient-dev python3-pip
$ pip install mysqlclient
```

The server.py file is included in the `server/` directory. To start the server you only need to open a terminal in the directory and enter

```
$ python3 server.py
```

To run the server you need to install `mysqlclient` as MySQLdb does not support python3. 

Also you need to modify the `MySQLdb.connect()` on line 7 with the proper server, username, password, database name to connect to your mysql database. To create the database you can use the `farm.sql` file included in the `client_server_test/` directory

The server should start running in a infinite loop on the HOST and PORT specified on line 70.

Also do not forget to change the HOST, PORT to proper values as per your server in the `client.py` file located in `raspberrypi/` directory on line 9.
