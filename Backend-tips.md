Technologies:
* Node.js
    * Express
* MySQL

To create new function using db use 'executeSql(query, callback)' e.g.  
``` JavaScript
function getTodos(){  
    executeSql('super query',  
        (err, result) => {  
            someCoolStuff();  
        });  
}
```  

If you need to use some data from this query (e.g. some GET) then you should use version with promise:  
``` JavaScript
function getTodos(){  
    return new Promise((resolve, reject) => {  
        executeSql('super query',  
            (err, result) => {  
                if(err) reject(err);  
                someCoolStuff();  
                resolve(sth);  
            });  
    });  
}
```  

To create new endpoint use sth similar to code below, changing get to post/put/delete if required:   
``` JavaScript
server.get('/endpoint', (req, res) => {  
    res.setHeader('Access-Control-Allow-Origin', '*');  
    doSth();  
});
```  