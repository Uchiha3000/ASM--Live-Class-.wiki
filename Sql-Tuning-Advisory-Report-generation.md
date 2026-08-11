# Sql Tuning Advisory Report generation

## Where is SQL tuning Advisory Report location present?

**Ans:** It is in the same location of AWR, ADDM, ASH reports.

**code:** `cd $ORACLE_HOME/rdbms/admin/`

## How to generate SQL Tuning Advisory Report?

Step 1: Go to the file location and search for sql file called **_sqltrpt.sql_**.

**code:** `cd $ORACLE_HOME/rdbms/admin/`

<img width="469" height="37" alt="image" src="https://github.com/user-attachments/assets/ab478125-a6e7-4854-b90b-b2de75bf0b47" />

**code:** `ll sqltrpt.sql`

<img width="641" height="89" alt="image" src="https://github.com/user-attachments/assets/60fc0792-07a1-49f8-9cf5-a3a031d573d3" />

Step 2: Next enter SQL prompt and run this command.

code:
```
@sqltrpt.sql
```

Step 3: As we run the above command it will show us 15 Most expensive SQL in the cursor cache and 15 Most expensive SQL in the workload repository.

<img width="954" height="858" alt="image" src="https://github.com/user-attachments/assets/5f52e64c-666f-4e01-8f9b-4e65613bc10f" />

15 Most expensive SQL in the cursor cache- It means 15 queries that took longer to execute than most queries in cursor cache which is in Library cache.

15 Most expensive SQL in the workload repository- It means 15 most expensive queroes according to our AWR report.

Step 4: Now it will ask for SQL id.

<img width="592" height="212" alt="image" src="https://github.com/user-attachments/assets/d329f74f-20c7-4409-906b-44d1a26295eb" />

So give the SQL id of the command for which you want to bring out Sql Tuning Advisory Report. I want to bring out the report on this query.

<img width="788" height="297" alt="image" src="https://github.com/user-attachments/assets/e9c1094c-d7e5-40d0-88ec-1d15eebe5e0a" />

So I enter its SQL id.

<img width="841" height="607" alt="image" src="https://github.com/user-attachments/assets/aa5abccc-fb59-4840-ad48-e70e20c8c5bb" />
 
Here is our report, it is showing no recommendation to improve the report.

## What is cursor cache?

**Ans:** Cursor Cache is an area in the Shared Pool of the SGA where Oracle stores information about SQL statements that have already been parsed, including their execution plans.

## How to get the SQL ids of queries?

**Ans:** We will get it from v$sql.

Step 1: Run some SQL statements.

Step 2: Now run this SQL Statement.

code:
```
select sql_id, sql_text from v$sql where sql_text like 'select * from sha_tables%';
```


See now we get the SQL id.

## How to generate a SQL Tuning Advisory Report of a particular query or How to create a SQL Tuning Advisory Report manually?

**Ans:** 

