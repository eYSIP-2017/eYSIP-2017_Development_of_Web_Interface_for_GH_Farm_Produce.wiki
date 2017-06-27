# Details about the various components and the problems we faced with them.

## _Client-Server Communication_

The project requires the weighing machine to communicate with the server to log the details about the produce.

We decided to use a threaded socket server to communicate the data to the server.

Currently we have separated the data storing and uploading part into `ghfarm.py` and `client.py`. The `ghfarm.py` is added into the crontab and is run on every boot, this script controls the weighing machine and it adds all the data to be sent into a file in form of json strings line by line. The `client.py` runs every 2 minutes and it sends all the lines present in the file written by
ghfarm.py, if any line is not sent then it written back to the file and is tried to be sent the next time the script runs . This system ensures that the system would work even if the Internet is not working for a small amount of time.

### Updates:

We changed the entire architecture of the client-server communication to make use of the better RESTful API. This solved the problems we had about of having to run two servers, since Django supports REST API. This has also made the communication free from deadlocks and also the code can now be easily changed to communicate with any other server.

### Previously:

**Problems:**

* The Deadlock conditions

  * The main reason for the deadlock conditions is when two send functions club and all the data is taken by only one receive function on the other side, effectively breaking the transfer flow and thus a deadlock condition occurs. Currently we have handled the deadlock condition by adding dummy send and receives to ensure no two data sends or receives can club together.

* Code
  * The current code for the project is quite poorly written, we are trying to make it more commented and if possible more object oriented making it more easy to use in the future. Also the current code would need to be updated when the vegetable identification for the crop_id is added into the system. Also it would require instant communication between the client and server which has not be implemented currently. 

* Server
  * Other problem we think we might face is getting the django server to run in parallel along with our tcp socket server. Currently we have left this part and deal with it when we are a little more familiar with django.

## _Backend_

The Back end of the system is written in Django which is a free and open source web development framework for Python. Both of us have previously never worked with Django and thus it took us time to understand the MVC architecture of Django and start working with it. 

**Problems:**

* Architecture
  * Django is based on the Model-View-Controller(MVC) architecture. Since we have never worked with it before it took time to understand the architecture and how to set up our project with it to make optimum use of the architecture. 

* Customizing
  * It was a little difficult to understand how templates, template inheritance and customizing the default Django settings works. Also getting bootstrap to work with Django proved to be quite a difficult task.

* Caching
  * One of a problem which we had never seen before was caching. The problem was that whenever the user filled up a form and was directed to a new page he can return to the filled up form by going back on the browser even tough the server code did not allow it. This was because of local caching by the browser. We later found a solution to this problem by including do not cache headers into HTTP response from the server.  


## _Front End_

We are using Boostrap v4 for the front end of our website. At the time of the project Bootstrap v4 still is in Alpha and has a number of bugs which would be mostly be fixed with the next release. Using bootstrap helps a lot with making the website responsive and also maintaining a standard look throughout the website. Most of the problems faced in frontend look to be trivial but fixing them requires a lot of trial and error, also integrating it into the Django templates proves to be quite challenging at times. 