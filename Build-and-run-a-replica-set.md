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
         
`bin/mongod --dbpath /mnt/db0 --replSet "rs0"`  test connection to replset and save in db0

**How to build, extract, run out of a mongo-tarball:**

1  ` tar cf <foldername>.tar.gz `

2  ` tar xf <foldername>.tar.gz `
Should have build a binary fodler with the extracted folders.

3 Use mongod out of /bin.
Hopefully it's alive :)

Comment: You have to set you language to C, otherwise you'll get errors.
` export LC_ALL=C ` 

** Run YCSB und set path ** 

Set path and test YCSB on the master:

1 ` ./bin/ycsb load mongodb -p mongodb.url=mongodb://<IP>:27017 -s -P workloads/workloada `

2 ` ./bin/ycsb run mongodb -p mongodb.url=mongodb://192.168.100.28:27017 -s -P workloads/workloada `

