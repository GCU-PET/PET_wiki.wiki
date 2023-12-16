https://github.com/GCU-PET/node_server.git   
    
server.js
The main file that runs our server and contains the major libraries declared.
Through this file, the server is opened, connected to the DB, and the codes of various routes files are executed.

/utils
There is currently a tokenUtils.js file in that folder.
Currently, our service stores login information in JWT format, and this file defines JWT-related functions to help with this.

/routes
This folder contains files containing code declaring various APIs.