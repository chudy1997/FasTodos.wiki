# This is a tutorial on how to setup MySQL server to work with our app

## Downloading


### Workbench
First download workbench from https://dev.mysql.com/downloads/workbench/
Open installer and every default option should be allright for installation.
### Server
First download MySQL Server from https://dev.mysql.com/downloads/installer/
Choose first version: ![what to download](https://i.imgur.com/C0d66WL.png)

If you downloaded MySQL workbench before you should see it inside installer like this:
![workbench installed](https://i.imgur.com/0CC4tvK.png)

Open installer -> click add -> choose MySQLServer x64 -> click green arrow pointing right -> next

Choose default options, add your password which you want to also include in project in your **configuration.json**

## Run server
Now the easiest way to run server is to open workbench and new schema fastodos and thats it:
![setup fastodos db](https://i.imgur.com/p9yGnOl.png)

You can check your usernames and password in workbench in this tab:
![usernames tab workbench](https://i.imgur.com/iWMHeeW.png)

Now edit your configuration.json with username and password you setup and you can run server.js!