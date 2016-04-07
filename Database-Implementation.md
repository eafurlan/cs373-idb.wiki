##Database Overview##

A databases is basically a gigantic mutating data-structure whose methods and operations of getting, removing, and optimizing are so abstract they require their own language. Relational databases are a particular subset of databases that use multidimensional arrays to store their data and (typically) the Structured Query Language (SQL) to access and modify data. In our project, we chose to use the my MySQL relational database over other database implementations for its ease of use and relatively small feature set overhead.

We currently use two MySQL databases in the development of ildb.me. One database is used to hold the temporary tables generated during the unit tests over basic SQL operations; the other database holds the scraped Bills and Legislators from govtrack.us.Our database also keeps track of the relations between bills and their sponsors and vice versa.

##Data Retrieval##

We use a number of queries to the GovTrack API to retrieve information about current legislators, the bills they sponsor, and the bills they cosponsor. A Python script makes these queries programmatically, and builds Bill, Legislator, and Sponsor Bill Association objects on the fly as Python dictionaries. These dictionaries are then dumped as JSON files so that they can be migrated into our database.

##Data Migration##

After scraping the raw GovTrack JSON and converting that into a set of JSON objects containing only the information we're interested in, we use another Python script to move those objects from JSON to the database. This script builds Bill, Legislator, and Sponsor Bill Association objects using the constructors in models.py, and populating the fields in those objects from the JSON outputted from the Data Retrieval step. The Bill and Legislator objects are constructed and committed to the database first, followed by the Sponsor Bill Association objects, so as to not violate foreign key constraints.

We start by populating the ildb-dev database, and then migrate to ildb-prod once we've confirmed that all the entries are correct. 