Write concern describes the guarantee that MongoDB provides when reporting on the success of a write operation. The strength of the write concerns determine the level of guarantee.[0]


**After starting mongo, open mongoshell and use:**

**`db.blogs.insert({title: 'new blog post'}, {writeConcern: {j: true}})`**

->blogs is the name of the new collection, that will be used and generated

->title means the entry in the collection, that will have the title "new blog post"

->writeConcern sets the write concern for every new entry, that we're inserting(j=>journaled)


while using `show collections` mongo will print out your collections(hopefully including blogs)


when you're typing `db.blogs` you will see all entries in the collection


(for printing more options use `db.blogs help()`)


now you have to switch to blogs with `use blogs`


**`db.blogs.setWriteConcern({w:2})`**

->asking for success of writing will be asked from the master and n-1 deamons in the ReplicaSet 

->you could set now the WriteConcern, you've got several options for setting:

**Unacknowledged** `({w:0})` ->ignores errors, no testing for reachability just printing

**Acknowledged**`({w:1})` ->one master in the replicaSet has to be reachable(or mongo will wait)

**Journaled** `({w:1, j:true})` ->writes down the changes before printing success

**Replica Acknowledged** `({w:2})` ->write-operation is usable on other machines of the ReplicaSet
(for more information: Write Concern Reference)

**getLastError Mute and print wirteConcern in ycsb**
Instead of printing the writeConcernObject we could print the writeconcern with `.getW()` in our MongoDbClient.java.


=======><==============

[0]http://docs.mongodb.org/manual/core/write-concern/


Hierarchy of Mongo:

ReplicaSet
|
Mongo Deamons
|
Collections
|
Entries

Note: Every deamon in a ReplicaSet uses the same collections. Here's just a way to show the Layers.