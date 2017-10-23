### Usage:

* http://127.0.0.1:5000/client/#  (# is client number) to view a specific client information
* http://127.0.01:5000/clients  to view a list of all clients

### Files:

* requirements.txt - required packages
* restApp.py - launch app from here
* client.py - functions for handling HTTP requests
* db_init.py - initializes (creates a 'data.db' file) an SQLite database with some records
* auth.py - authentication functions
* user.py - find user by username or id (for authentication purposes)

**You have to authenticate before using POST/PUT/DELETE.**
Currently, there is only one user which is hard-coded:
- username: elad
- password: password

1.  Send a POST request to http://127.0.0.1:5000/auth with the above credentials in a JSON format.
2.  Receive the access token from the server
3.  With each following POST/PUT/DELETE request, attach a header with Key: Authorization and  Value: JWT XXXXX
   where XXXXX is the access token. (note the space between JWT and XXXXX)
   
The app contains a database of clients with 5 records. 
Tested succesfully on:

* Windows 8 64bit
* Python 3.4
* PyCharm 2016.2
* Postman