Welcome to the odbc-dbsync-py wiki!

# Introduction

This application is a non-intrusive, ODBC based table/database synchronization software, written in Python. Out of the box, it can handle 1 and 2 way insert/update synchronization on tables of similar schema. It requires tables to have primary key(s) to function. "time modified" timestamps>  are also required for update synchronization. 

# Installation

This application requires "[pyodbc](https://github.com/mkleehammer/pyodbc)" to run. this can be installed with `pip install pyodbc`, consult Python documentation on pip usage. 

# Configuration

Synchronizations are configured through **.job** files located in **bin**. Example file:

> [SYNC]
> connectionString1=dsn=needles
> connectionString2=dsn=needlesLocal

> [cases]
> #1 for 1->2, 2 for 1<->2
> direction=1
> syncInterval=10

> table1Name=cases
> table1pkCol=casenum
> table1modTimeCol=date_modified
> table1dontUpdate=casenum

> table2Name=cases
> table2pkCol=casenum
> table2modTimeCol=date_modified
> table2dontUpdate=casenum

## Fields

