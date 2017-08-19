This page will document how to run the application in your local machine.

### 1. Before running this app make sure the mongo database instance is up and running.
1.1 Steps to run the MongoDb server, we'll use the default config for the Mongo-server:
* Open Terminal, if mongo is set in your env variable then type:

`mongod -dbpath /Users/anupamrakshit/Documents/study/Spark_MongoDB/MongoSparkLabs/MongoDB_Spark/mongodb/data/db`

* If mongo-installed path is not set navigate to the installed directory and find mongod and type the above command.
_where, arg -dbpath is the directory where the database will be created and config files for the MongoDb-server can be found_

1.2 Step to create a database and load data in this Database.(_this will be handled in the java api, very soon_)
* Minimise the current shell where the Mongo-server is running. Open up new window, fire the command;

`mongo`
_navigate to installed directory of mongodb if environment variable is not set._
_This is the mongo-shell, we fire queries directly to the Mongo-server through this shell._

* Let's load some data now, type:
`use mongoSpark;`
_this command switches to the database mongoSpark, if not present creates the database._

* Now, to import a file directly to mongo database, there is a tool called **mongoimport**. We need to open a new terminal window, and from the home path, type:
`mongoimport -d mongoSpark -c EVA_ --type csv --headerline --file /Users/anupamrakshit/Documents/study/Spark_MongoDB/MongoSparkLabs/MongoDB_Spark/src/main/resources/data/EVA_.csv `
_where -d signifies the database name, -c is the collection, --type denotes the file type if not json, --headerfile signifies it has a header file, --file contains the file location of the csv file._

* Verify this import in the mongo-shell. Switch to mongo-shell and fire:
 `db.EVA_.find().count();`
_it will show the no. of documents in the collection._
    
* Now, we're ready to fetch these documents from mongodb and use for transformations using Spark. If you don't want the mongo shell, you can close it but make sure the mongod shell is still running.

### 2. Let's start our JAVA app:
1. Build and run the app using maven command: `mvn clean install` and then 'mvn spring-boot:run`.

TODO: complete doc for shut down procedure.
