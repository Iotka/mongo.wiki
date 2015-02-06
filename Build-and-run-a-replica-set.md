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

**Run YCSB und set source** 

Set path and test YCSB on the master:

1 ` ./bin/ycsb load mongodb -p debug=true -p mongodb.url=mongodb://<IP>:27017 -s -P workloads/workloada `

2 ` ./bin/ycsb run mongodb -p debug=true -p mongodb.url=mongodb://<IP>:27017 -s -P workloads/workloada `

**Starting mongoshell at the master**

1 switch directory to ` /mnt `

2 run ` bin/mongo `

**Showing MongoDB stats**

1 ` show dbs ` print a list of all database

2 `use <db>` switch to selected database 

3 `show collections` show all collections for chosen database

4 `db.<collection>.stats()` show stats for chosen collection

Notice: 

1 `db.help()` show help for database methods

2 `db.<collection>.help()` show help for collection methods

**Starting YCSB-shell for master**

1 `./bin/ycsb shell mongodb -p mongodb.url=mongodb://<ip>:27017 -P workloads/workloada`

2 `help` prints help

3 `read key <key>` reads key

4 `scan key <count>` prints given key 

**Changing number of recordcount**

1 `./bin/ycsb shell mongodb -p mongodb.url=mongodb://<ip>:27017 -P workloads/workloada -p recordcount=100000`

or

1 changing file ~/YCSB/workloads/workloada and sets statically number of count
