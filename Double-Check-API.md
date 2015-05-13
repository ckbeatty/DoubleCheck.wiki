## Handle GET request from brower
In the server file, you will need to add the following code to allow node to return the added javascript files. This is just a basic example and can easily be modified.  
```
if (req.url === '/node_modules/DoubleCheck/register.js') {  
       console.log("Serving register.js");  
       fs.readFile('./node_modules/DoubleCheck/register.js', function(err, page) {  
         res.writeHead(200, {'Content-Type': 'text/javascript'}); 
         //console.log("Page: " + page);  
         res.end(page);  
       });   
     }  
     else if (req.url === '/node_modules/DoubleCheck/login.js') {   
       console.log("Serving login.js");  
       fs.readFile('./node_modules/DoubleCheck/login.js', function(err, page) {   
         res.writeHead(200, {'Content-Type': 'text/javascript'}); 
         //console.log("Page: " + page);
         res.end(page); 
       }); 
     }  
```

## Register Page Javascript  
The register.js page can be found in the node_modules/DoubleCheck/register.js. To link it in you own webpage, simply add this line of code:  
 `<script src= "$homelocation/node_modules/DoubleCheck/register.js></script>`  
 
To gain functionality all password fields must be labeled with class= "password" button/input must have class= "button", lastly form must have class= "doubleCheckForm". The array that is created is called the "timesArray"

## Login Page Javascript  
The login.js page can be found in the node_modules/DoubleCheck/login.js. To link it in you own webpage, simply add this line of code:  
    `<script src= "$homelocation/node_modules/DoubleCheck/login.js></script>`  

To gain functionality all password fields must be labeled with class= "password" button/input must have class= "button", lastly form must have class= "doubleCheckForm". The array that is created is called the "timesArray".

## createUser(string username, `POST.timesArray`, [callback])
Will create the user in the DoubleCheck Database, callback will return 0 if successful, otherwise 1. The DoubleCheckArray will be added as the last item on your form that is labeled with "class=doubleCheckForm"

## checkUser(string username, `POST.timesArray`, [callback])
Will check the specified user in the DoubleCheck Database, callback will return 0 if successful, otherwise greater than 0. Possible error codes:    
* null: some server error, will log the error (most likely wrong values given)
* 0: Successful login
* 1: Unsuccessful login 
The DoubleCheckArray will be added as the last item on your form that is labeled with "class=doubleCheckForm"

##  deleteUser(string username, [callback])  
Deletes specified user from the DoubleCheck Database, callback will return 0 on success, otherwise return 1  

## modifyUser(string username, `POST.timesArray`, [callback])  
 Changes specified user in DoubleCheck database. Will only work if user exists in database. Returns 0 if successful, 1 otherwise
