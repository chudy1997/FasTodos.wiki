* Install node and npm (https://nodejs.org/en/download/)
* Install and setup mysql (https://github.com/chudy1997/FasTodos/wiki/MySQL-Setup)

* Paste in console: git clone https://github.com/chudy1997/FasTodos
* Go to directory 'FasTodos' and paste in console: 
    * npm install
    * npm i yarn

* Run mysql, set up the user with password and create database. Then paste this configuration to file 'configuration.json'. 
    * Configuration example:
``` JSON
{
    "host": "127.0.0.1",
    "user": "user",
    "password": "password",
    "database": "fastodos"
}
```
You can run mysql by going to 'Task Manager', clicking on 'Services' and finding MySQL, and running it there.

If everything went fine, then you should be able to run:
* server with 'node server/server.js'
* client side with 'yarn dev'.

If you have found this instruction not working, please let me know, sending e-mail to 'karolbartyzel@interia.pl'.


