#Database
###SQLite vs. MongoDB
MongoDB is a non-relational database which provides superior flexibility for handling data. It stores data as documents, which are collections of organized data and the equivalent of a table in SQLite . Data is stored in a hierarchical tree structure, which keeps it organized and makes it easy to interact with. MongoDB allows querying of the database, which is very similar to how data is retrieved in SQLite. Since the way data is interacted with is so similar, MongoDB has become very popular with people transitioning from SQL to [noSQL](http://s3.amazonaws.com/info-mongodb-com/MongoDB_Architecture_Guide.pdf). 

In SQLite, searches are either ‘all or nothing’, meaning that they either completely execute or do not execute at all. However, in MongoDB the idea of ‘all or nothing’ only exists for a [single document](https://www.thoughtworks.com/insights/blog/nosql-databases-overview). This can be a problem if an operation is supposed to change multiple documents and gets interrupted unexpectedly. This would lead to inaccurate data. As a result, extra care needs to be taken to maintain data integrity.  SQLite databases are also generally easier to implement, but at the cost of having a more rigid structure.

###Current Configuration
![](https://github.com/ikinsella/squall/blob/master/images/database.png)
SQLite was used for initial development. SQLite was much simpler to implement in the short term and since only a small amount of data is being stored initially this solution better meets our immediate needs. By choosing SQLite the database was able to get built faster, while still allowing for all the user submitted data to get stored correctly. Additionally, the structure of an SQL database lends itself readily to a relational structure. This makes it ideal for the various field relations used in the web application forms.

Eventually a noSQL database, MongoDB, will be used in the future since it is much more flexible and can better store the results obtained from HTCondor. MongoDB will only be used to store the results JSON documents. This is because results from HTCondor can take numerous structures and MongoDB is easy to query. The SQLite database will still be in use for the web application from data. 

#Web App
###Flask
Flask is a [Python] (https://www.python.org) framework used to construct the web application. It utilizes [Werkzeug](http://werkzeug.pocoo.org) and [Jinja 2] (http://jinja.pocoo.org) to deliver powerful HTML and debugging utilities. Primarily used in smaller web applications, Flask also provides standard and extensible templates for development and requires relatively minimal set up. You can read more about Flask [here](http://flask.pocoo.org/).

###API
The web application also utilizes an application programming interface (API). Through integration with a web application, the API facilitates cross talk and data sharing between systems. Further information on APIs can be found [here](https://en.wikipedia.org/wiki/Application_programming_interface).