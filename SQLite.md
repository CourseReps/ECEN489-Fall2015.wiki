#Brief introduction
SQLite is an embedded SQL database engine, it is [self-contained](https://www.sqlite.org/selfcontained.html), [serverless](https://www.sqlite.org/serverless.html), [zero-configuration](https://www.sqlite.org/zeroconf.html), [transactional](https://www.sqlite.org/transactional.html). The code for SQLite is in the [public domain](https://www.sqlite.org/copyright.html) and is thus free for use for any purpose.

##Getting started with SQLite

###Download 
* Get a copy of the prebuilt binaries for your machine, or get a copy of the sources and compile them yourself. Visit the [download page](https://www.sqlite.org/download.html) for more information. If you have some problems in compiling SQLite, you can follow the instruction [here](https://www.sqlite.org/howtocompile.html).

###Basic commands
* _Create a database_
    sqlite3 <name>.db
* _Create a table_
    create table <table name>(<col1name> <col1type>, ..., <colnname> <colntype>);
It have 5 [datatypes](http://www.sqlite.org/datatype3.html), _NULL_, _INTEGER_, _REAL_, _TEXT_, _BLOB_.
* _Insert a row_
    insert into <table name> values(<value 1>, <value 2>, ..., <value n>);
* _Delete a row_
    delete from <table name> where <colname>=<colvalue>;
* _Modify the table data_
    update <table name> set <columnn> = <new value> where <column1> = <value>
* _Fetch data in the table_
    select * from <table name>; //get all the data in the table and display them
    select <col1>, <col2>..., <coln> from <table name>; //get the data from the columns listed above and display them
* _Delete the table_
    drop table <table name>;
##References
[http://sqlite.org/](http://sqlite.org/)
[http://www.tutorialspoint.com/sqlite](http://www.tutorialspoint.com/sqlite)