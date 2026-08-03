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

## Introduction to Query Optimizer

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

### How to tune a query as a DBA?

**Ans:** 

Step 1: I do generate explain plan.

Step 2: Checking if there is full table scan or not.

Step 3: If yes, looking why index not used.

Step 4: Checking if cost is optimal.

Step 5: Looking for better plan.

## How optimizer works?
