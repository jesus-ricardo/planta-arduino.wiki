# Run node Server
go to server directory

**Windows**

`cd C:\planta-arduino\server;`

**Linux**

`cd /planta-arduino/server;`

and then execute

`npm install`

`node app`

default port is **8888**.

# Run mongod database
execute:

**Windows**

`mkdir C:\mongodb;`

`mkdir C:\mongodb\data;`

`mongod --dbpath C:\mongodb\data`

**Linux**

`sudo mkdir /var/mongodb;`

`sudo mkdir /var/mongodb/data;`

`sudo mongod --dbpath /var/mongodb/data`