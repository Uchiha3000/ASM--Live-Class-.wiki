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

Then our average active session is 7.76, so we can interpret it as this within each second there is 7 active sessions being created.