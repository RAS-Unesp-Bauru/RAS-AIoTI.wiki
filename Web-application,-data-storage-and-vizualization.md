# SQL server

<p align="center">
  <a href="https://www.mysql.com">
    <img src="https://www.mysql.com/common/logos/includes-mysql-167x86.png" alt="Oracle MySQL logo" width="167" height="86">
  </a>
</p>


All data generated from all programs are saved in a SQL Database stored in MySQL server. Node-red work as a subscriber in MQTT server connection, receiving payloads and storing in database.

For each program we create two tables. The first one store program generated content like a list with the program uses and interaction time. The second table stores data for debug purposes like the starting and stopping program time, this is helpful in cases of unexpected crashes, to identify how many hours the program are not working.

The first table is intended to be used in a Web application (described in next section), the second is just for internal debug information.

Each table will be described in following subsections

## Face recognition table
This table has four tables:
id: This is an int primary key data (to easy identification of data) with auto increment enable
nome: This is a varchar(255) for storing the name of the person who tries to enter the room.
acesso: This is a varchar(255) for storing the allowed access or not status.
time: This is a varchar (255) for storing the current time received from the node-red server.
```
CREATE TABLE recon(id INT AUTO_INCREMENT PRIMARY KEY, nome VARCHAR(255), acesso VARCHAR(255), hora VARCHAR(255));
```


## People flow table
This table has three fields: 
id: This is an int primary key data (to easy identification of data) with auto increment enable
num: This is an int field store the number of people in a room, that information is get from the camera using the algorithm made in python.
time: This is a varchar (255) for storing the current time received from the node-red server.

```
CREATE TABLE people(id INT AUTO_INCREMENT PRIMARY KEY, num INT, time VARCHAR(255));
```

## 3D-printer table
This table has three fields:
id: This is an int primary key data (to easy identification of data) with auto increment enable
status: This is a varchar(255) for storing the 3D-printer status that comes from the program.
time: This is a varchar (255) for storing the current time received from the node-red server.

```
CREATE TABLE printer(id INT AUTO_INCREMENT PRIMARY KEY, status VARCHAR(255), time VARCHAR(255));
```

## Logs table
For each program were create a “Lof_table” containing three fields:
id: This is an int primary key data (to easy identification of data) with auto increment enable
status: This is a varchar(255) for storing the program status (initialization or stopping)
time: This is a varchar (255) for storing the current time received from the node-red server.

### Face-recognition_log table
In this table instead of using “time” were used “hora” that is the brazilian translation. We let this in this field so you do not have problems with node-red, when editing node-red MySQL node
```
CREATE TABLE recon_log(id INT AUTO_INCREMENT PRIMARY KEY, info VARCHAR(255), hora VARCHAR(255));
```

### People-Flow_log table

```
CREATE TABLE people_log(id INT AUTO_INCREMENT PRIMARY KEY, status VARCHAR(255), time VARCHAR(255));
```

### 3D-Printer_log table

```
CREATE TABLE printer_log(id INT AUTO_INCREMENT PRIMARY KEY, status VARCHAR(255), time VARCHAR(255));
```
