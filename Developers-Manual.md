#Code access
You can find and download in the code page or by doing Fork

#Project code
The code is managed on 'github' ,involving The MEAN Stack

#License

This code is open-source, under the copy rights of The MIT License (MIT) And "Azrieli - Jerusalem Collage of Engineering".

#Directory structure and files in the project


##Server side
Contains of two major parts :

1. utils
2. Routes

###utils
contains the functions that were built to provide certain functionality against the server and the DB

Files Included:

1. mongo.js :  Provides functions to do CRUD against the DB
2. email.js :  Provides functions to send emails
3. writeToClient.js :  Provides functions to respond to the client
4. auth.js : Provides functions to Authenticate the user and set his Roles

###routes
contains the routing that links the Urls to the utils

Files Included:

1. auth.js :  Provides the routes to login,register,user roles ,set session
2. database.js :  Provides the routes for the CRUD methods against the DB

###test
contains the unit testing for the utils

Files Included:

1. database.test.js  :  Provides the tests to the mongo.js ,  auth.js utils
2. server.test.js    :  Provides the tests for the basic server functionality such loading express and vendor libraries


#Compilation & Running

#Checking

#Bugs

For bugs you can open an issue through [Issues board](https://github.com/Nexxado/ProjectHands/issues)