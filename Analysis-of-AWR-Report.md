# Analysis of AWR Report

<img width="981" height="526" alt="image" src="https://github.com/user-attachments/assets/69768158-5516-49b1-b04b-157f78e7a707" />

## During AWR report generation, we noticed there is only a single snapshot ID. What does it mean, and what are the reasons?

**Ans:** It means that the system was able to take only a single snapshot. The reasons could be:-

1. The Database was not running.
1. Database was restarted
1. Instance was generated just now.

## How to check snapshot interval and retention?

**code:**
```
select snap_interval, retention from dba_hist_wr_control;
```

<img width="802" height="466" alt="image" src="https://github.com/user-attachments/assets/0850611b-92e9-428d-b32f-8dc7601990cf" />

Snap interval: It means the time between two snapshots. Here it is set to 1 hour.

Retention: It means how much old snapshot is kept in the system. Here it is set to 8 days

## How to generate a snapshot manually?

code:
```
EXEC DBMS_WORKLOAD_REPOSITORY.CREATE_SNAPSHOT;
```

<img width="511" height="118" alt="image" src="https://github.com/user-attachments/assets/bf73278b-0a33-4f23-bbfc-41f631253111" />

Now we check the new snapshots by running the Awr report generation query.

code:
```
cd /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/ 
```

code:
```
@awrrpt.sql
```
<img width="763" height="493" alt="image" src="https://github.com/user-attachments/assets/0ab38317-f52f-486e-a512-1f46c7c4aea7" />

<img width="818" height="312" alt="image" src="https://github.com/user-attachments/assets/f73aaae2-0c49-4dfb-8fcb-2e8fb26adfe4" />

See these are the new snapshots.

## How to change the snap interval and retention?

**Ans:** We are changing the snap interval from 1 hour to 15 minutes and retention will remain the same as 8 days.

code:
```
BEGIN
    DBMS_WORKLOAD_REPOSITORY.MODIFY_SNAPSHOT_SETTINGS(
    interval => 15,
    retention => 11520
    );
    END;
    /
```

<img width="632" height="345" alt="image" src="https://github.com/user-attachments/assets/e9d1512b-5c08-4520-8c87-ed918815543a" />

Here everything is set in minutes so for snap interval it's 15 and retention it's 11520.

## What is the difference between Elapsed time and DB Time?

<img width="892" height="352" alt="image" src="https://github.com/user-attachments/assets/b7c69929-e5a5-42b6-9528-57b959a0cb20" />

**Ans:** 

Elapsed time: It is the time duration within which the AWR report has been generated. 

DB Time: The total time spent by all the sessions in the Database during the elapsed time is called the DB Time. The Background process are not incuded in the DB time, it includes only the sessions that is executing the transactonal data.

<img width="1031" height="426" alt="image" src="https://github.com/user-attachments/assets/0afbf0cd-893b-46a3-922b-a4c09100132b" />

## How to determine if a DB time is good or bad?

**Ans:** 

## When can we consider if a session is active?

**Ans:** A session is considered active when it is either using CPU or waiting for other resources like fetching data from disk, using memory, I/O, locking, etc.

## What do you mean by average active session?

**Ans:** It is the total active session time by elapsed time, or Database time (i.e. DB time) by elapsed time 

<img width="606" height="266" alt="image" src="https://github.com/user-attachments/assets/c70efa13-133c-4ef7-8e3f-707c88d01496" />

If our Db time is 466, and Elapsed time is 60.

<img width="892" height="352" alt="image" src="https://github.com/user-attachments/assets/2af26cb4-5eb6-4be7-8e04-5263ccdb6586" />

Then our average active session is 7.76, so we can interpret it as this within each second there is 7 active sessions being created. We have CPU count as 40

**Remember, Average Active Sessions (AAS) should never be more than the CPU count. If it happens, then CPU condition will worsen and outage will happen**

1. AAS<CPU => GOOD
2. AAS=CPU => CPU is exhausted, slowness observed, DB hang, and outage.

## Which situation requires AWR, ASH, and ADDM reports?

**Ans:** 

ASH (Active Session History): We want to identify a query and why it is executing so slowly. 

ADDM (Automatic Database Diagnostic Monitor): Whenever we generate AWR report, ADDM report is generated and attached at the bottom of AWR report automatically from 12c onwards.

AWR (Automatic Workload Repository): We generate an AWR report when we need to investigate database performance over a specific period, especially when users report slowness or you notice a performance issue.

## Analysing AWR reports:-

### Top ADDM findings

<img width="547" height="192" alt="image" src="https://github.com/user-attachments/assets/c198d697-8b8f-4033-9d9f-d1884eb8067e" />

It shows the actual stats and the root cause of the issue. If we want the  SQL statement, we can generate an SQL tuning advisory report. This finding shows:-

**Top SQL statements:** This means ADDM determined that Top SQL statements accounted for about 59.07% of the active-session activity during the analyzed period. In other words, SQL statements were the biggest contributor to the workload/performance problem. 

**Commits and Rollbacks:** About 12.04% of the active-session activity was associated with commits and rollbacks. This can indicate that transaction processing is contributing significantly to database activity.

**Top Segments by "User I/O" and "Cluster":** About 4.65% of the activity was associated with particular database segments experiencing User I/O or Cluster-related activity. ADDM is pointing toward specific tables, indexes, or other segments that may deserve investigation.

**Undersized SGA:** ADDM estimates that an undersized SGA contributed around 4.20% of the active-session activity. This means ADDM believes the SGA configuration may be too small for the workload, potentially causing additional physical I/O or other memory-related inefficiencies.

### **Active Session History**

<img width="663" height="245" alt="image" src="https://github.com/user-attachments/assets/32ed3fe6-fa6d-4a25-b501-63284d303a4e" />

We have found even ASH report in AWR report. So we don't even need to separately generate ASH report.

### **ASH: Top SQL with top events**

<img width="1160" height="357" alt="image" src="https://github.com/user-attachments/assets/d91ce8c5-1c31-4ab8-8bf2-a2ce04697f1c" />

It just shows that in the DB 31% of the activity was done by this query. 

### **ASH: Top SQL with Top source**

<img width="1256" height="355" alt="image" src="https://github.com/user-attachments/assets/3649b3d9-6b90-4890-8140-54b2a61d99c0" />

It shows which query is taking more rows to execute at the DB layer.

### **ASH: Top Sessions**

<img width="1512" height="295" alt="image" src="https://github.com/user-attachments/assets/39581852-89ab-43de-8366-11610d3217ef" />

It shows the top sessions which were running.

### **ASH: Top Blocking Sessions**

<img width="900" height="272" alt="image" src="https://github.com/user-attachments/assets/32e4fc95-b9e0-46ad-80cd-82352aced0d1" />

It shows that which session is blocking and if we can kill it or not, after contacting the application team.

### **Top DB objects**

<img width="837" height="232" alt="image" src="https://github.com/user-attachments/assets/b117c593-bc90-435c-b8d2-50ac7d610b53" />

It shows which DB objects were used or hit during 1 hour.

## ADDM report

<img width="533" height="383" alt="image" src="https://github.com/user-attachments/assets/f613eb25-0c9e-474d-a202-a16638b78c65" />

It will give me more details in a more advanced way than the ASH report could.

## Wait Events Analysis

### 1. Log File Sync

Meaning: Occurs when a user session commits a transaction and waits for redo to be written to disk.

Causes:

* Small redo log file size
* High commit frequency
* Slow disk I/O

Resolution:

1. Increase redo log file size
1. Add more redo log groups

Check log switch frequency: ``select * from v$log_history;``

_**If log switches are frequent (more than 10–15 per hour), resizing is recommended.**_

### 2. DB File Sequential Read

Meaning: Single block read operation.

Occurs during:

* Index access
* Row retrieval using index

Indicates:

* Index usage
* Potential disk latency if wait time is high

### 3. DB File Scattered Read

Meaning: Multi-block read operation.

Occurs during:

* Full table scans

Indicates:

* Large table scans
* Missing or inefficient indexing

### 4. Log File Parallel Write

Meaning: Redo is being written to disk by background processes.

Indicates:

* Disk I/O bottleneck if wait time is high.