Welcome to the PyGTAPAgg wiki!

# First days of development.

## Great to think of GTAP outside of domain specific software which is powerful, but limited in capabilities to increase productivity and efficiency. 

Now working on data structures to store and access GTAP aggregation schemes.  It is liberating to consider data structures other then CSV files.  Now considering SQLite and Json formats for storing user data.  Started out thinking SQL was the way to go, but the table structure of SQL does not exactly fit, since the data structures of regions, sectors, and endowments should allow for augmented grouping data, such as trade agreements for regions, in addition to the user groupings.  Flexibility is very helpful.  After reviewing Json and seeing that it can integrate well with Python dictionary and list structures, I think it is worthwhile trying a NoSQL data structure based on Json and native python data structures. 