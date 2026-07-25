# Introduction to Performance Tuning

## What is performance tuning?

**Ans:** Performance Tuning is the process of improving the speed and efficiency of a database by identifying and fixing performance issues, so that queries and applications run faster while using system resources effectively.

The primary goal of Performance Tuning is:-

1. Improve query execution speed.

1. Reduce response time.

1. Optimize CPU, memory, and disk usage.

1. Increase overall database performance.

1. Support more users without slowing down.

## Who tunes?

**Ans:** When working on Performance Tuning, several teams come together to perform Performance Tuning. These teams are:-

1. Database Administrator

1. System Administrator

1. Storage Administrator

1. Network Administrator

1. Application Architects

1. Application Designers

1. Application Developers

<img width="1917" height="1081" alt="image" src="https://github.com/user-attachments/assets/d31d161b-0294-4675-8a76-637f38d729e1" />

## What are the responsibilities a DBA has in Performance Tuning?

**Ans:** 

## If a SQL problem arises, is the Storage team responsible for handling it?

**Ans:** 

Suppose we are performing a select operation. When performing this operation, we are taking data from the data file; the data files are present in ASM, and ASM is a compilation of disk groups. A disk group is a combination of multiple disks, and disks are managed by the Storage team. Since we are inputting and outputting data, that means I/O is happening; if I/O is increased, that means CPU is increased, which results in memory being affected.

_**Actually, multiple teams are required to handle a SQL problem. A DBA needs the application team to tell him which SQL is causing the problem. Which Data are you trying to extract that is causing this problem.**_

A single DBA can't tune individually, if you are a very efficient DBA with wide range of infra knowledge, then it is possible. Otherwise, a DBA will need the help of other teams to do tuning. 

## What does DBA tune?

**Ans:** 

<img width="1877" height="998" alt="image" src="https://github.com/user-attachments/assets/a949f29f-063c-4368-ac0d-a5958b9e09cf" />

Within an instance, as a DBA, we can tune its SGA, PGA, and background processes. If we want to perform tuning at instance level, we need to change database structure. We can change data types; we can also perform purging activities. We can do instance configuration if we know the parameters. 

In OS level we can tune I/O, CPU, memory, and top-most resources. Since Swap is also part of memort as a DBA we can check swapping also. We can also check OS parameters. _**OS parameters responsibility generally falls under the server team.**_
 
## What command is used to check I/O, CPU, memory and Swap?

**CPU:** ``top``

<img width="775" height="772" alt="image" src="https://github.com/user-attachments/assets/6c085eb8-2caa-4bca-973f-abff302102f7" />

**Memory & Swap:** ``free -g``

<img width="800" height="110" alt="image" src="https://github.com/user-attachments/assets/e1e53325-62d6-413a-9419-c99f5c68ac98" />


**I/O:** ``iostat``

<img width="985" height="270" alt="image" src="https://github.com/user-attachments/assets/fd68abc9-9f05-44af-9e7b-912a4fe044ea" />

## What does a DBA tune in Server, Instance, DB objects and SQL Tuning?

**Ans:** 

Server Optimisation includes CPU, Memory, Swap, I/o, Disk Optimisation, and network.

Instance Tuning includes SGA, PGA, Shared Pool, Large Pool, Java Pool, Buffer Cache, Redo Log Buffer Cache, File, and background processes.

Database Object tuning includes managing Tablespace utilization, FRA utilization, ASM utilization, Creating Indexes, Partitioning, Purging, Capacity planning, Fegmentation, stale stats working, and redo log building.

SQL Tuning includes working on inefficient SQL queries. 

<img width="1916" height="1077" alt="image" src="https://github.com/user-attachments/assets/c3e33cc0-bfae-40b1-bfe2-ba4b27bc2b9e" />


## What is SQL tuning and why do we need it?

**Ans:** SQL Tuning is the process of optimizing SQL queries so that they execute faster and use fewer system resources such as CPU, memory, and disk I/O.

SQL Tuning is needed because poorly written or inefficient SQL queries can slow down the entire database. By tuning SQL statements, a DBA can improve performance and reduce resource usage.

_**There are many benefits to SQL tuning:-**_

1. Improves query execution speed.
1. Reduces CPU, memory, and disk I/O usage.
1. Improves application response time.
1. Reduces database workload.
1. Allows more users to access the database efficiently.
1. Improves overall database performance.

# How to Tune?

**Ans:**

### Basic Diagonistics: 

For checking problems in session we use the view v$sessions and for checking long-running sessions the view we use is v$session_longops.

Session code: 
```
SELECT SID,
       SERIAL#,
       USERNAME,
       STATUS,
       EVENT,
       WAIT_CLASS,
       SECONDS_IN_WAIT
FROM V$SESSION
WHERE STATUS = 'ACTIVE';
```

Long-running sessions code:
```
SELECT SID,
       SERIAL#,
       OPNAME,
       SOFAR,
       TOTALWORK,
       ROUND(SOFAR/TOTALWORK*100,2) AS PERCENT_COMPLETE
FROM V$SESSION_LONGOPS
WHERE SOFAR <> TOTALWORK;
```

Dynamic Performance views lets us health-check particular objects. Such as data file, alert log.

<img width="1828" height="1092" alt="image" src="https://github.com/user-attachments/assets/7609c4bf-06d1-4e68-82a1-254c1e2689d9" />

## Types of Report

For each level of analysis like server, instance, Database objects, SQL tuning, there are different reports. Some of the reports are:-

1. AWR
1. ADDM
1. ASH
1. Statspack
1. SQL Tuning Advisory Report

Each report is generated depending on the test case.

