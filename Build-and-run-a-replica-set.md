*How to build an replica set:

*'1  mongod --replSet "rs0" ## build replica set named "rs0"
*2  mongo                  ## mongo shell connection
*21 rs.initiate()          ## initialize replica set
 *2 rs.conf                ## verify
 *3 rs.add(<ip>)           ## add secondaries
 *4 rs.status              ## check status of machines'


*How to run:

*1  Open mongo shell on the primary and check status
*2  Move to secondaries and test connections to their database
   f.ex. 1 mkdir /mnt/db0                                 ## build folder for the database
         2 mongod --dbpath /mnt/db0 --replSet "rs0"       ## test connection to replica set and save in db0