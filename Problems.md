# Problems we faced while carrying out the Project.

## Client-Server Communication

The project requires the weighing machine to communicate with the server to log the details about the produce.

We decided to use a threaded socket server to communicate the data to the server.

Currently we have separated the data storing and uploading part into `ghfarm.py` and `client.py`. The `ghfarm.py` is added into the crontab and is run on every boot, this script controls the weighing machine and it adds all the data to be sent into a file in form of json strings line by line. The `client.py` runs every 2 minutes and it sends all the lines present in the file written by
ghfarm.py, if any line is not sent then it written back to the file and is tried to be sent the next time the script runs . This system ensures that the system would work even if the Internet is not working for a small amount of time.

**Problems:**

* The Deadlock conditions

  * The main reason for the deadlock conditions is when two send functions club and all the data is taken by only one receive function on the other side, effectively breaking the transfer flow and thus a deadlock condition occurs. Currently we have handled the deadlock condition by adding dummy send and receives to ensure no two data sends or receives can club together.

* Code
  * The current code for the project is quite poorly written, we are trying to make it more commented and if possible more object oriented making it more easy to use in the future. Also the current code would need to be updated when the vegetable identification for the crop_id is added into the system. Also it would require instant communication between the client and server which has not be implemented currently. 

* Server
  * Other problem we think we might face is getting the django server to run in parallel along with our tcp socket server. Currently we have left this part and deal with it when we are a little more familiar with django.