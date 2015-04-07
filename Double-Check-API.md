## Register Page Javascript  
The register.js page can be found in the node_modules/DoubleCheck/register.js. To link it in you own webpage, simply add this line of code:  
 `<script src= "$homelocation/node_modules/DoubleCheck/register.js></script>`  
 
To gain functionality all password fields must be labeled with class= "password" button/input must have class= "button", lastly form must have class= "doubleCheckForm"  

## Login Page Javascript  
The login.js page can be found in the node_modules/DoubleCheck/login.js. To link it in you own webpage, simply add this line of code:  
    `<script src= "$homelocation/node_modules/DoubleCheck/login.js></script>`  

To gain functionality all password fields must be labeled with class= "password" button/input must have class= "button", lastly form must have class= "doubleCheckForm"

## createUser(string username, string DoubleCheckArray, [callback])
Will create the user in the DoubleCheck Database, callback will return 0 if successful, otherwise 1. The DoubleCheckArray will be added as the last item on your form that is labeled with "class=doubleCheckForm"

## checkUser(string username, string DoubleCheckArray, [callback])
Will check the specified user in the DoubleCheck Database, callback will return 0 if successful, otherwise greater than 0. Possible error codes:    
* null: some server error, will log the error (most likely wrong values given)
* 0: Successful login
* 1: Users times were not within the allowed contraints
* 2: Users took to long between a key press or held a key down too long
* 3: Array lengths were not the same size
* 4: Username did not exist in the database  
The DoubleCheckArray will be added as the last item on your form that is labeled with "class=doubleCheckForm"

##  deleteUser(string username, [callback])  
Deletes specified user from the DoubleCheck Database, callback will return 0 on success, otherwise return 1  

## modifyUser(string username, string DoubleCheckArray, [callback])  
 Changes specified user in DoubleCheck database. Will only work if user exists in database. Returns 0 if successful, 1 otherwise
