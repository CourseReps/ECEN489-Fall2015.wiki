#Brief introduction
SQLite is an embedded SQL database engine, it is [self-contained](https://www.sqlite.org/selfcontained.html), [serverless](https://www.sqlite.org/serverless.html), [zero-configuration](https://www.sqlite.org/zeroconf.html), [transactional](https://www.sqlite.org/transactional.html). The code for SQLite is in the [public domain](https://www.sqlite.org/copyright.html) and is thus free for use for any purpose.

##Getting started with SQLite

###Download 
* Get a copy of the prebuilt binaries for your machine, or get a copy of the sources and compile them yourself. Visit the [download page](https://www.sqlite.org/download.html) for more information. If you have some problems in compiling SQLite, you can follow the instruction [here](https://www.sqlite.org/howtocompile.html).

###Basic commands
* __Create a database__

        sqlite3 <name>.db

* __Create a table__

        create table <table name>(<col1 name> <col1 type>, ..., <coln name> <coln type>);

It have 5 [datatypes](http://www.sqlite.org/datatype3.html), _NULL_, _INTEGER_, _REAL_, _TEXT_, _BLOB_
* __Insert a row__

        insert into <table name> values(<value 1>, <value 2>, ..., <value n>);

* __Fetch data in the table__

        select * from <table name>; //get all the data in the table and display them

        select <col1>, <col2>, ..., <coln> from <table name>; //get the data from the columns listed above and display them

* __Delete a row__

        delete from <table name> where <col name> = <col value>;

* __Modify the table data__

        update <table name> set <columnn> = <new value> where <column1> = <value>


* __Delete the table__

        drop table <table name>;

You can find more commands [here](http://www.sqlite.org/cli.html)

##References
[http://sqlite.org/](http://sqlite.org/)

[http://www.tutorialspoint.com/sqlite](http://www.tutorialspoint.com/sqlite)

##Useful link
[http://sqlite.org/cintro.html](http://sqlite.org/cintro.html)