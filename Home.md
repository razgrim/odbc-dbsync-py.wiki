Welcome to the odbc-dbsync-py wiki!

# Introduction

This application is a simple non-intrusive, ODBC based table/database synchronization service script, written in Python. Out of the box, it can handle 1 and 2 way insert/update synchronization on tables of similar schema. It requires tables to have primary key(s) to function. "time modified" timestamps are also required for update synchronization. 

This software and guide assumes you have reasonable SQL proficiency to understand the configuration and risks of this software. **Note: Although this software has a 2 way sync feature, it should not be used on critical data.** The 2 way sync methodology is based on comparing time modified on two rows and determining which is more recent. Winner takes all, and the most recent row will completely overwrite the least recent. 

# Installation

Dependencies: 
[pyodbc](https://github.com/mkleehammer/pyodbc) to run. this can be installed with `pip install pyodbc`, 

python-dateutil 'pip install python-dateutil'

consult Python documentation on pip usage. 

To synchronize tables, the table must already exist in both locations, with a similar schema. Similar schema means: same number of columns, same column names. You do have some flexibility with table names, see below.  

# Configuration

Synchronizations are configured through **.job** files located in **bin**. Example file:

[SYNC]

connectionString1=dsn=database1

connectionString2=dsn=database2

[cases]

#1 for 1->2, 2 for 1<->2

direction=1

syncInterval=10

table1Name=cases

table1pkCol=casenum

table1modTimeCol=date_modified

table1dontUpdate=casenum

table2Name=cases

table2pkCol=casenum

table2modTimeCol=date_modified

table2dontUpdate=casenum

## Details
* **[SYNC]** Contains connection strings for the two databases you are trying to sync. See [pyodbc getting started](https://github.com/mkleehammer/pyodbc/wiki/Getting-started) and more for DSN structuring. 
* **connectionString1**: Connection string to first (source) database.
* **connectionString2**: Connection string to second (target) database. 
* **[tableSyncName]** odbc-dbsync-py assumes that all sections which aren't [SYNC], are definitions for table synchronizations. Make one of these sections for each table you want to sync between the two specified databases. 
* **direction**: Which direction to sync. '1' for one way sync from connection1String to connection2String. '2' for two way sync between both connections. 
* **syncInterval**: How long to pause, in minutes, between synchronizations. 
* **table1Name**: Name of the "source" table from connection 1. 
* **table1pkCol**: Primary key, to match table values on. If table has multiple primary keys, you may enter sql code to parse these primary keys into a single pk value such as (string(pk1,pk2)) _(untested)_. These will be used in the select statement, and the "where" block of update statements. 
* **table1modTimeCol**: If you want row changes to synchronize, you must specify a column indicating "time modified" that odbc-dbsync-py can use to determine which row contains the most recent information. Note that if the row is modified on both sides, the row with the most recent "time modified" will overwrite the other. 
* **table1dontUpdate**: Columns on this table that should NOT be updated. You want to list your PK's here, comma separated. 
* **table2....** Configure these entries same as above, but for the destination table. Your configuration for both will likely be identical. 

