## A Brief Introduction to MongoDB

Unlike relational databases modeled after SQL, which store their data in webs of interconnected tables, MongoDB is a relatively new non-relational database system that stores data in documents. Each database consists of multiple _collections_ which in turn consist of many of these _documents_. These documents are stored in JSON format so that any collection within the database appears as an array of Javascript Objects. MongoDB's implementation of database documents in JSON makes it simple to access and modify data in the database through the familiar language of Javascript. This page will walk users through the access and manipulation of Luther Course Proposal's MongoDB database.

## Starting and Setting Up the Luther Course Proposal Database

In order to use MongoDB, the database service must first be initialized with the command
```
sudo service mongod start
```
This will allow processes running in the same environment to access the Mongo database. If you have not done so already, please make sure that the database is populated with all appropriate data by following the instructions in [Setup](Setup). 

## Interacting with the Mongo Shell

We can now interact with the database directly by accessing the Mongo shell. To access the Mongo shell, open a terminal and use the command
```
mongo
```
This will open up a new Mongo shell.

### Showing and Switching Databases

The Mongo shell may not default to accessing the Luther Course Proposal database. You can check the current database by typing
```
db
```
Luther Course Proposal makes use of the `apcdata` database. Check that this database is present by entering the command
```
show dbs
```
which will list all of the databases Mongo has access to.

Switch to using the Luther Course Proposal database by typing
```
use apcdata
```
For the rest of the current session (or until you switch databases again), the `db` term will refer to `apcdata`.

### Collections and Documents

We can examine the various collections stored in the database by typing
```
show collections
```
Each of these collections is a list of javascript objects with structures defined in the [Database Listings](Database Listings). The objects (or documents) in each collection can be viewed by typing
```
db.collection_name.find()
```
The `find()` function, when given no arguments, simply returns a list of all objects in the collection. However, `find` can take a Javascript object as an argument that will serve as a search term, returning only the objects that fit this parameter. For example,
```
db.proposals.find({"owner":"luthma01@luther.edu"})
```
will return a list of all proposals owned by user `luthma01@luther.edu`.

### Modifying a Proposal from the Shell

It may be important to make changes to proposals that are already in the database. For instance, the course with ID 10111483 may be offered in the fall, but the proposal statues that it will be offered in the spring. To make the change, we use the `$set` operator in conjunction with the `update` function as follows:
```
db.proposals.update({ "_id" : 10111483 }, { $set : { "terms" : ["FALL"] } })
```
The first argument is a Javascript object that specifies which objects are to be affected by the update, just like in the example using `find` above. The second argument is an object containing information about what to do in the update. The `$set` key indicates that the key-value pairs in its associated value object (here containing merely the `terms` key-value pair) should be added to or updated in the object specified by the first parameter. In this example, we set the `terms` attribute of the proposal whose `_id` is `10111483` to the list `["FALL"]`.

Additional documentation can be found in the official Mongo shell reference located [here](https://docs.mongodb.com/manual/reference/mongo-shell/).