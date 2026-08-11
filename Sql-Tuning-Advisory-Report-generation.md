# Sql Tuning Advisory Report generation

## Where is SQL tuning Advisory Report location present?

**Ans:** It is in the same location of AWR, ADDM, ASH reports.

**code:** `cd $ORACLE_HOME/rdbms/admin/`

## How to generate SQL Tuning Advisory Report?

Step 1: Go to the file location and search for sql file called **_sqltrpt.sql_**.

**code:** `cd $ORACLE_HOME/rdbms/admin/`

Step 2: Next enter SQL prompt and run this command.

code:
```
@sqltrpt.sql
```

Step 3:  


## What is cursor cache?

**Ans:** Cursor Cache is an area in the Shared Pool of the SGA where Oracle stores information about SQL statements that have already been parsed, including their execution plans.

## How to get the SQL ids of queries?

**Ans:** We will get it from v$sql.

