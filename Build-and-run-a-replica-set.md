**How to build an replica set:**

`mongod --replSet "rs0"` build replica set

`mongo     `  mongo shell connection

`rs.initiate() `  initialize replica set
 
`rs.conf` verify

`rs.add(<ip>)`  add secondaries

` rs.status` check status of machines'


**How to run:**

1  Open mongo shell on the primary and check status

2  Move to secondaries and test connections to their database
   
f.ex.

`mkdir /mnt/db0  ` build folder for the database
         
`mongod --dbpath /mnt/db0 --replSet "rs0"` test connection to replica set and save in db0