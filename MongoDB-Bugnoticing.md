* mongoDb shows more open connections than secondarys available 

* while testing with ycsb, the members of the replicaSet decide to change primary and secondary status
--> trying to test writeConcern Acknowledge while using wrong database on mongo, didn't used ycsb database than mongo