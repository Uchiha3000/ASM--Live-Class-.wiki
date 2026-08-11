# Query Optimizer

Today's topic will cover these points:-

1. Introduction to Query Optimization
1. How Query Optimizer works?
1. Optimizer Components and Operations
1. Who influences optimizer?
1. Adaptive Query Optimization
1. Optimizer Limitation vs Improvements
1. New Optimization Techiniques
1. Q & A

# Introduction to Query Optimizer

### Types of Queries:-

1. **DQL:** SELECT
1. **DDL:** CREATE, ALTER, DROP, TRUNCATE
1. **DML:** INSERT, UPDATE, DELETE
1. **DCL:** GRANT AND REVOKE
1. **DTL:** COMMIT, ROLLBACK, SAVEPOINT

### What is a optimizer?

**Ans:** It is just a program or package or PL/SQL code. It is built into the Oracle Database. It helps to generate the best plan and to make the query efficient.

The optimizer is the brain of the Database. 

It is the responsibility of the optimizer to decide the best plan for execution. If there is any slowness in performance, which is generally due to the optimizer not knowing the best execution plan. Then it is the responsibility of the DBA.

For example, a select query takes 2-3 seconds for its execution because the optimizer knows the best plan. The optimizer will make a good plan if its knows the current stats of the Database. If it is misguided, which means that it doesn't know the current stats of the database, then it will make bad plans. Which will lead to dropping database efficiency, here comes the responsibility of a DBA to guide the optimizer
***************************************************************************************
_### Why does Oracle charge so much for their databases compared to open source Database?_

_**Ans:** It is because in Oracle DB we encounter way fewer performance errors compared to open source DB. As the chances of the optimizer making good execution plans are way lower. There in open source we generally have to make execution plans manually.**_

_It also gives a 100% data guarantee, while PostgreSQL gives you a 92-95% data guarantee. It means that there is a chance of data loss when using PostgreSQL, which is an open source Database. There is no chance of data loss in an Oracle DB. This is exactly why Oracle charges so much for its licenses._
*****************************************************************************************
### What is Full table scan? 

**Ans:** A Full Table Scan is a method in which Oracle reads every block of a table to find the required rows.

Remeber Full Table scan is done by orale when index are not present, or unavailabe at the moment, or using a index is not more efficient.

For example, a book contains 5000 pages; we want the content of a single page, so we read the whole book from page one and then answer that the desired content is on this page number. It is too inefficient, so we generally check out the index right; similarly, reading the full book page by page is a full table scan and just getting to the content by reading the index is called an index scan.

### What is the difference between Explain plan and Execution plan?

**Ans:**

Explain Plan: Explain Plan is a feature that displays the execution plan chosen by the Oracle Optimizer without actually executing the SQL statement.

Execution Plan: An Execution Plan is the actual plan used by Oracle when executing a SQL statement. It shows how Oracle accessed the data and may include runtime statistics such as the number of rows processed and execution time.

**Interview Answer:** Explain Plan displays the execution plan that the Oracle Optimizer estimates it will use without executing the SQL statement. An Execution Plan shows the actual plan Oracle used after the query was executed and can include runtime statistics such as actual rows processed, elapsed time, and resource usage. Therefore, the Execution Plan provides more accurate information for performance tuning.

| Explain Plan | Execution Plan |
|--------------|----------------|
|Shows the plan Oracle expects to use.|Shows the plan Oracle actually used to execute the query.|
|Generated before execution.|Generated after or during execution.|
|Does not execute the SQL statement.|Executes the SQL statement.|
|Based on optimizer estimates.|Based on the actual execution.|
|Does not show actual rows processed.|Can show actual rows processed, elapsed time, and statistics.|

### How to check explain plan and statistics?

**Ans:** We can check explain plan  with autotrace.

code:
```
set autotrace
```

<img width="683" height="98" alt="image" src="https://github.com/user-attachments/assets/d378387d-ed4d-4745-b604-2f7ee42756e4" />

See we can set autotrace with three options:-

1. Trace only
1. Explain
1. Statistics

So we want to see explain plan and statistics, so let's set autotrace.

code
```
set autotrace on explain statistics
```

<img width="406" height="66" alt="image" src="https://github.com/user-attachments/assets/57adcc60-a4aa-4dba-b10e-8264f3dedc81" />

Now lets run a query and check our explain plan and statistics.

code:
```
select count(*) from employees;
```

<img width="822" height="701" alt="image" src="https://github.com/user-attachments/assets/5d54a515-0d25-4220-ae32-c258b83a7bcf" />

Although it says execution plan, it is actually the explain plan. We can't see the execution plan because is optimizer internal.

### How to check the explain plan of a single query? 

Ans: Let's check the explain plan of the query **"select count(*) from employees;"**.

code:
```
explain plan for select count(*) from employees;
```

code:
```
select * from table(DBMS_XPLAN.DISPLAY);
```

<img width="1093" height="932" alt="image" src="https://github.com/user-attachments/assets/26c900d8-bfb6-434c-8995-a893911077a1" />

### Check out how cost differs in a full table scan and index scan using explain plan- "https://github.com/Uchiha3000/LINUX_docx/wiki/INDEXES"

### How to tune a query as a DBA?

**Ans:** 

Step 1: I do generate explain plan.

Step 2: Checking if there is full table scan or not.

Step 3: If yes, looking why index not used.

Step 4: Checking if cost is optimal.

Step 5: Looking for better plan.

### Is there any guidelines which I follow and my query will be tuned?

**Ans:**

# How optimizer works?

<img width="1885" height="924" alt="image" src="https://github.com/user-attachments/assets/ce56f612-2e4e-452c-a6fa-8c89d9ec6d87" />

## What is Query transformer?

**Ans:** Query transformer is a component of Oracle Optimizer. It rewrites the SQL query written by the user to a equivalent form, so that Optimizer can better understand it, and so that the query can be executed more efficinetly. 

Some examples to help better understand are listed below:-

<img width="1696" height="776" alt="image" src="https://github.com/user-attachments/assets/dbe26940-e8a6-4028-a835-5011194b3fbe" />

<img width="1179" height="470" alt="image" src="https://github.com/user-attachments/assets/8ba35e99-77e5-4303-bd12-9d299a04b600" />

<img width="1662" height="809" alt="image" src="https://github.com/user-attachments/assets/42c9404b-7d03-4ac5-9ecf-ed3b4d9d385d" />

## What is estimator?

**Ans:** It will help Oracle choose the best execution plan based on its estimate of selectivity, cardinality and cost.

Selectivity is a measure of how many rows satisfy a query condition. It helps the Oracle Optimizer determine whether using an index or performing a full table scan is more efficient.

Selectivity indicates how selective a condition is.

High selectivity → Very few rows match the condition.
Low selectivity → Many rows match the condition.

The Optimizer uses selectivity to estimate the number of rows (cardinality) and choose the best execution plan.

## What is Plan Generator?

**Ans:** Optimizer will generate multiple execution plans,  but will select the best plan based on Selectivity, Cardinality and Cost. 

# Who influences Optimizer?

<img width="1876" height="1078" alt="image" src="https://github.com/user-attachments/assets/2f7c6b3c-f4f5-4945-abc4-132ef93fade9" />

**Ans:** The influencers who influence Query optimizer in a bad way are:-

1. Statistic Calculation- It is the biggest problem, which is data. The optimizer doesn't know the correct data. For example, we are given a task of booking 20 plane tickets for 20 people. But one day before the flight, 18 people cancelled, so we suffered a loss of 18 people.  So we made the best plan, but still we suffered a loss. Similarly, Optimiser will make the best plan if it has all the correct data; if it has incorrect or insufficient data, it will make a bad plan. Like if someon deleted some data, then optimizer will make bad plan because it is making plan based on previous data.

1. init parameter- It the value of a parameter is wrong, then optimzer will make a bad plan. Some memory parameters are SGA, PGA, shared pool, db cache, large pool.

1. Plan Management
1. Hints
1. SQL profiles
1. Sessions/Users/Connections

## What are the things in init parameter that improves the Query Optimization?

**Ans:** init Parameter are the one who control Optimizer behaviour. If we have the following parameters in the parameter file, then we will improve the query performance. 

* Optimizer Mode
* Cursor Sharing
* Optimizer Dynamic Sampling
* Optimizer Features Enable
* Optimizer Index Caching
* Optimizer Index Cost Adj
* Db File Multiblock Read Count
* Star Transformation Enabled
* Optimizer use pending statistics
* Optimizer use sql plan baseline

# Optimizer Limitations vs Improvements

## Introduction to Optimizer Statistics

Stats- Information related to the database or related components of DB objects.

By using statistics Optimizer can create, select execution plans, to get a query at a faster rate.

DB resources include CPU, memory and I/O. There is always a resource crunch on these three things. Sometimes even though we have enough CPU, memory and I/O, still Optmizer is getting misguided. It is due to the problem of Optimizer itself.

So we can say that if more resources are being used then the performance is degrading and if less resources is being used then performance is increasing.

<img width="737" height="390" alt="image" src="https://github.com/user-attachments/assets/ff198040-4c15-40ef-a01e-db5194a408fd" />

## Why does the optimizer needs statistics?

**Ans:** It needs statistics to:-

* Generate a better explain plan

* Boost Query Performance

* Reduce Cost

* Capture better Cardinality

## What are the statistics optimizer needs to know?

**Ans:** Optimizer needs to know:-

* Types of Data
* Data Distribution
* Approx. number of rows
* Null/Distinct values
* Clustering factors

## What types of Statistics can I gather?

**Ans:** It collects Table stats, Column stats, index stats, system stats and extended stats.

### What it collects and where to find information?

<img width="1838" height="1061" alt="image" src="https://github.com/user-attachments/assets/cfe2ec9d-8690-4d70-b758-079408b1e462" />

## Best Method to Gather Optimizer Statistics

### How to Gather Statistics

<img width="1806" height="863" alt="image" src="https://github.com/user-attachments/assets/e678a4a6-11cc-4da3-a5fa-487472ff3d76" />

### When was the DBMS_STATS package first introduce?

**Ans:** Since Oracle 8i.
 
<img width="1900" height="1013" alt="image" src="https://github.com/user-attachments/assets/1bd189a8-c625-49a7-bac7-1ddbc9d2a442" />

<img width="1918" height="1075" alt="image" src="https://github.com/user-attachments/assets/f8cb80f3-9321-44d4-8417-74594177642e" />

<img width="1850" height="915" alt="image" src="https://github.com/user-attachments/assets/1f616909-56ac-4b0f-aec8-283f5d4a41f8" />

<img width="1892" height="987" alt="Screenshot 2026-08-04 140629" src="https://github.com/user-attachments/assets/e3f859be-5871-426e-be2d-155776d4a453" />

# LIVE PRACTICE:-

## What is stale stats in Oracle?

**Ans:** Stale statistics are statistics that no longer accurately represent the current data in a table because the table's data has changed significantly. For example, if an EMP table originally has 1,000 rows and Oracle gathers statistics for it, but later 900,000 more rows are inserted, the old statistics still describe the table as having around 1,000 rows, making them stale. Since the Oracle Optimizer uses these statistics to choose an execution plan, inaccurate statistics can cause it to choose an inefficient plan. The DBA can refresh or gather the statistics using DBMS_STATS. We will read more about gathering statistics down below.

## How to gather statistics?

Step 1: Create a user, give it DBA privileges, and within it create a table.

This is the creation of a user named pintu.

code:
```
create user pintu identified by oracle account unlock;
```

<img width="637" height="74" alt="image" src="https://github.com/user-attachments/assets/bbdeb4e0-1515-479d-8ad8-82b71e215910" />

This is giving pintu the roles DBA and connect

code:
```
grant dba, connect to pintu;
```

<img width="368" height="193" alt="image" src="https://github.com/user-attachments/assets/d4c7ef35-5b38-47a2-8e1d-9999bc7c8099" />

Now login to pintu and create a table.

code:
```
conn pintu/oracle
```

code:
```
create table employees (
emp_id number,
emp_name varchar2(50),
salary number
);
```

code:
```
insert into employees ( emp_id, emp_name, salary )
select level,
'Employee_'||LEVEL,
LEVEL * 1000
from dual
connect by level <=100;
```

code:
```
commit;
```

<img width="589" height="317" alt="image" src="https://github.com/user-attachments/assets/75fab077-6a15-400d-87b5-da51bedc7c38" />

<img width="187" height="107" alt="image" src="https://github.com/user-attachments/assets/66fc2b31-bae1-4fec-9110-e4d9ec3e9cca" />

Step 2: Now lets check the statistics of pintu's created table employees.

code:
```
SELECT owner, table_name, num_rows, blocks, avg_row_len, stale_stats,
last_analyzed FROM dba_tab_statistics WHERE owner='PINTU' AND table_name = 'EMPLOYEES';
```

<img width="907" height="373" alt="image" src="https://github.com/user-attachments/assets/ca1e57cd-415b-4eb7-83aa-1362c18b512b" />

So these columns num_rows, blocks, avg_row_len, stale_stats, last_analyzed are empty becuase optimizer is not aware of the newly created table nor about it's data or stats.

Step 3: So now lets gather statistics of this employees table created by Pintu. 

code:
```
exec DBMS_STATS.GATHER_TABLE_STATS (ownname=> 'PINTU' , TABNAME=> 'EMPLOYEES');
```

So now that pur statistics are gathered lets check our stats again.

code:
```
SELECT owner, table_name, num_rows, blocks, avg_row_len, stale_stats,
last_analyzed FROM dba_tab_statistics WHERE owner='PINTU' AND table_name = 'EMPLOYEES';
```

<img width="940" height="269" alt="image" src="https://github.com/user-attachments/assets/0e4a8f0b-d064-46f5-87ee-d20d3855d074" />

## What does stale stats no means?

<img width="956" height="227" alt="image" src="https://github.com/user-attachments/assets/ee5ae031-8a8c-43cd-9963-507797c5e06c" />


Ans: It means that there are no stale stats, which means all of our stats are up to date, if it shows yes then that means our stats are not up to date.


Since there are no stale stats, so lets make some. Let's add 5000 new records in the employees table from pintu user. 

code:
```
insert into employees ( emp_id, emp_name, salary )
select level,
'Employee_'||LEVEL,
LEVEL * 1000
from dual
connect by level <=5000;
```

<img width="1272" height="119" alt="image" src="https://github.com/user-attachments/assets/ab21fa39-555c-4e45-bc56-fbe3fa3d40d3" />

Now let's check the stale stats.

code:
```
SELECT owner, table_name, num_rows, blocks, avg_row_len, stale_stats, last_analyzed FROM dba_tab_statistics WHERE owner='PINTU' AND table_name = 'EMPLOYEES';
```

<img width="887" height="217" alt="image" src="https://github.com/user-attachments/assets/1dbc4fbf-52f5-44d4-b319-48c61d69d2a5" />

So let's gather stats again.

code:
```
exec DBMS_STATS.GATHER_TABLE_STATS (ownname=> 'PINTU' , TABNAME=> 'EMPLOYEES');
```

<img width="1584" height="287" alt="image" src="https://github.com/user-attachments/assets/9f72d3f2-698a-4043-9de1-fba57be396f1" />

