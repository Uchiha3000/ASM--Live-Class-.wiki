# Report Generation(AWR/ADDM/ASH)

## AWR Report Generation

Every file that we execute, like utlrp.sql, catalog.sql, catproc.sql, stays in this directory location **"$ORACLE_HOME/rdbms/admin/"**

code:
```
cd $ORACLE_HOME/rdbms/admin/
```

<img width="1816" height="812" alt="image" src="https://github.com/user-attachments/assets/86df4429-528d-4850-80b7-d67e186f8f41" />

There are more than 500+ files in this location.

So, for AWR report generation, we need the file named **awrrpt.sql**. It stands for **Automatic Workload Repository Report**.

<img width="695" height="487" alt="image" src="https://github.com/user-attachments/assets/dea5676e-830c-47b9-a600-4fc1ac4f1e7d" />

Step 1: Go to this file location.

code:
```
cd $ORACLE_HOME/rdbms/admin/
```

<img width="1816" height="812" alt="image" src="https://github.com/user-attachments/assets/86df4429-528d-4850-80b7-d67e186f8f41" />

Step 2: Next login to SQL prompt.

code: ``. oraenv``

code: ``prod``

code: ``sqlplus / as sysdba``

<img width="665" height="300" alt="image" src="https://github.com/user-attachments/assets/192f72b6-36a9-415b-9dc1-0b4011ba4dbd" />

Step 3: Now run the file named **awrrpt.sql** from SQL prompt.

code:
```
@awrrpt.sql
```

<img width="890" height="687" alt="image" src="https://github.com/user-attachments/assets/95cc954c-3662-4a4c-8ec9-c1c52d24c84d" />

We should always generate the report in html format, it is default format too.

<img width="894" height="687" alt="image" src="https://github.com/user-attachments/assets/7565c038-ce20-4cb0-a240-a8d92d45f517" />

Now we are asked to enter the number of days for which you want to generate AWR repot. I am giving 1. 

_**By default we can only generate AWR report of previous 8 days. So remember that in sysaux data file snapshots of DB are stored in Matrices format, AWR report are generated from there, as only previous 8 days worth of snapshots are stored in the sysaux datafile.**_

Then it is asking for the starting and ending snapshots.

<img width="667" height="685" alt="image" src="https://github.com/user-attachments/assets/145f0c97-95c7-4f69-a925-20b022ef50a2" />

After that, it will ask for the report name. I am using the default name.

<img width="1814" height="742" alt="image" src="https://github.com/user-attachments/assets/1fab0e15-1191-4c66-b1cd-410060a5405a" />

As you can see that a html code is being generated. 

<img width="495" height="203" alt="image" src="https://github.com/user-attachments/assets/fd9f06ad-1cc0-48f7-8b1a-a59890f494cd" />

Our report has completed its generation.

Step 4: Now we can see that our report is generated in this location **"/u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin"**.

<img width="622" height="67" alt="image" src="https://github.com/user-attachments/assets/75c8686b-83f9-4dfe-bf6f-aba437205977" />

Step 5: Now, to view this AWR report, we are gonna have to send it to the software shared folder. So we log in as the root user and send it.

code:
```
cd /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/
```

code:
```
cp awrrpt_1_90_92.html /media/sf_Software/awrrpt_1_90_92.html
```

<img width="880" height="447" alt="image" src="https://github.com/user-attachments/assets/6016b4a6-c011-4e66-8c9e-313e1c66567e" />

Step 6: Now we can see that our AWR report is in the software folder.

<img width="1917" height="912" alt="image" src="https://github.com/user-attachments/assets/00b6246b-ed82-4906-9365-d3cba2e6cac0" />

Check the AWR report from here only.

****************************************************************************************************************

## What is the difference between Elapse time and DB time in AWR report?

<img width="873" height="197" alt="image" src="https://github.com/user-attachments/assets/3f41991b-2ef3-4bd0-9c57-20715e49b219" />

**Ans:** Elapsed time is the time period for which the AWR report is generated, here elapsed time is showing 60.09 minutes which means that a AWR report of 60 mintues is generated.

DB time is the time for the amount of work done in the DB in this elapsed time 60 minutes. During 1 hours of duration how much work has been done, it is showing 84 minutes.



## ADDM Report

Previously, before 12c, we used to create an ADDM report, but nowadays it can be found at the bottom of the AWR report.

<img width="1922" height="995" alt="image" src="https://github.com/user-attachments/assets/8203fe09-f80e-419e-9e38-f0bf34b13673" />

## What is ADDM report?

Ans: After the AWR report is generated, an ADDM report is generated, which shows its findings of problems and solutions for those problems from AWR report.

_ADDM **(Automatic Database Diagnostic Monitor)** is an Oracle performance diagnostic tool that automatically analyzes database performance and identifies the root causes of performance problems, along with recommendations to resolve them._

## What are the 5 wait events that you have faced?

**Ans:** The  5 wait events that I have faced are:-

1. Log file sync

1. DB file scattered Read

1. Buffer Busy waits

1. enq: TX - index contention

1. Undo segment extension

## Interview Question: How to fix wait events?

## What is a load profile in AWR report and why is it important?

**Ans:** The Load Profile is a section of the AWR report that shows the average workload performed by the Oracle database per second and per transaction during the selected snapshot period.

The Load Profile helps a DBA understand:-

* How busy the database is.
* How much work the database performs every second.
* Whether the workload is normal or unusually high.
* Whether there is a sudden increase in user activity.

## What is instance efficiency percentage?

**Ans:** Instance Efficiency Percentage is a section of the AWR report that shows how efficiently the Oracle database instance is using its resources, such as memory and SQL execution.

## What is log file sync wait event? How to resolve it?

**Ans:** 

****************************************************************************************************************

## ADDM Report Generation

Step 1: Go to this file location.

code:
```
cd $ORACLE_HOME/rdbms/admin/
```

<img width="1816" height="812" alt="image" src="https://github.com/user-attachments/assets/86df4429-528d-4850-80b7-d67e186f8f41" />

Step 2: For ADDM report generation, we need the SQL file named **"addmrpt.sql"**.

code:
```
ls -ltrh addm*.sql
```

<img width="653" height="157" alt="image" src="https://github.com/user-attachments/assets/2ca8eca3-8f9b-48c7-84fa-37900278799c" />

Step 3: Next login to SQL prompt.

code: ``. oraenv``

code: ``prod``

code: ``sqlplus / as sysdba``

<img width="665" height="300" alt="image" src="https://github.com/user-attachments/assets/192f72b6-36a9-415b-9dc1-0b4011ba4dbd" />

Step 4: Now run the file named **addmrpt.sql** from SQL prompt.

code:
```
@addmrpt.sql
```
<img width="722" height="812" alt="image" src="https://github.com/user-attachments/assets/0ccdf536-3c14-4d97-b532-1f4aa7f50922" />

Now we specify the start and end snap id. After that, we can give the addm report name, or press enter to let it take it's default name. 

<img width="769" height="477" alt="image" src="https://github.com/user-attachments/assets/76c441aa-9802-4349-b3db-183ddc4be33f" />

<img width="862" height="831" alt="image" src="https://github.com/user-attachments/assets/20cc7c15-d0dd-4189-9674-94aa5e82c4c3" />

Step 5: Now our ADDM report has been generated under the name **"addmrpt_1_94_99.txt"**. This is in the file location **"/u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin"**. So lets check it out.

code:
```
ls -ltrh addmrpt_1_94_99.txt
```

Step 6: Since it is a text file we can directly view it from here using vi editor or cat command. We don't need to send it to shared folder, so that we could have viewed it from Windows.

code:
```
vi addmrpt_1_94_99.txt
```

**OR**

code:
```
cat addmrpt_1_94_99.txt

```

<img width="465" height="55" alt="image" src="https://github.com/user-attachments/assets/9785de91-a2e6-4015-8fa4-109139eeeb65" />

<img width="1327" height="1170" alt="image" src="https://github.com/user-attachments/assets/c616e1c8-9724-47ec-89ba-cace0930cb04" />

<img width="915" height="812" alt="image" src="https://github.com/user-attachments/assets/bef22ad1-f702-443a-a508-a829ea54b5cd" />

****************************************************************************************************************

## ASH Report Generation


Step 1: Go to this file location.

code:
```
cd $ORACLE_HOME/rdbms/admin/
```

<img width="1816" height="812" alt="image" src="https://github.com/user-attachments/assets/86df4429-528d-4850-80b7-d67e186f8f41" />

Step 2: For ASH report generation, we need the SQL file named **"ashrpt.sql"**.

code:
```
ls -ltrh ash*.sql
```

<img width="637" height="182" alt="image" src="https://github.com/user-attachments/assets/1ddbfe17-ed2c-425c-a826-49c8dcda5217" />

Step 3: Next login to SQL prompt.

code: ``. oraenv``

code: ``prod``

code: ``sqlplus / as sysdba``

<img width="665" height="300" alt="image" src="https://github.com/user-attachments/assets/192f72b6-36a9-415b-9dc1-0b4011ba4dbd" />

Step 4: Step 4: Now run the file named **ashrpt.sql** from SQL prompt.

code:
```
@ashrpt.sql
```

After this, we will give the report type, which will be HTML.

<img width="662" height="507" alt="image" src="https://github.com/user-attachments/assets/71f21487-6c43-4370-8cb9-31b086deee9c" />

<img width="895" height="667" alt="image" src="https://github.com/user-attachments/assets/4eaa97de-1b29-4f92-bd52-80b66d31d24d" />

Now it will ask us the report begin time, since we just started the database so we will just **ENTER**. It will show us the report of the last 15 minutes

<img width="921" height="697" alt="image" src="https://github.com/user-attachments/assets/28ba0aea-cc89-4572-8f40-b6f941aa5e22" />

At the end it will show report end.

<img width="600" height="196" alt="image" src="https://github.com/user-attachments/assets/8e02ede4-1610-4dd0-8039-9d012bb8379c" />

Step 5: Now we will check our ASH report, which is generated under the name **"ashrpt_1_0730_1156.html"**.

code:
```
ls -ltrh ash*.html
```

<img width="717" height="96" alt="image" src="https://github.com/user-attachments/assets/157a8720-97a0-42ec-80a3-f39f4a64aff4" />

Step 6: Since it is in HTML format, we need to send it to the shared software folder so we can view it from Windows.

code: `su - root`

code:
```
cp /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/ashrpt_1_0730_1156.html /media/sf_Software/ashrpt_1_0730_1156.html
```

<img width="1722" height="245" alt="image" src="https://github.com/user-attachments/assets/5b9f0063-5170-4ec8-bfcc-d5dfd00faf90" />

See here is our ash file.

<img width="1301" height="852" alt="image" src="https://github.com/user-attachments/assets/67a6a9aa-8506-4c67-b281-26008509c33b" />

Let's view it.

<img width="962" height="1087" alt="image" src="https://github.com/user-attachments/assets/f0ad100c-ab00-49ef-949c-c7abe8937333" />


# Link to Download Report

AWR report download link: [awrrpt_1_90_92.html](https://github.com/user-attachments/files/30534782/awrrpt_1_90_92.html)

ADDM report download link: [addmrpt_1_94_99.txt](https://github.com/user-attachments/files/30534842/addmrpt_1_94_99.txt)

ASH report link: [ashrpt_1_0730_1156.html](https://github.com/user-attachments/files/30534797/ashrpt_1_0730_1156.html)


# Interview Questions

## Q. If application team approaches you that they are facing application slowness, what troubleshooting/steps will you check for this scenario?
### &
## Q. If application team raised P1 Ticket to DBA queue saying that client is not able to perform DB Transactions, what troubleshooting/steps will you check for this scenario?

**Ans:**

Step 1: Login to Database via sql prompt.

Step 2: Check Load on DB server. Plus check if server is responding or not.

Step 3: Check alertlog

Step 4: Check Listener Status

Step 5: Check Tablespace utilization

Step 6: Check Recovery Area utilization

Step 7:  Check ASM Diskgroup utilization

Step 8: Check Filesystem utilization

Step 9: Check Deadlock Session

Step 10: Check LRTs (Long Running Transactions)

Step 11: Check Blocking session

## Q. What action will you take as DBA admin if DB server is not accessible?

**Ans:** We will contact the server team.

Step 1: Inform Incident Manager to engage Server team in a bridge call.

Step 2: Immediately Park the Ticket to Server Ops/Admin Team.

Step 3:Inform your manager on priority.

## Q. If you received a call from IM that all DB services are down and client want all team to be engage in a bridge call to troubleshoot the issue on immediate basis. What will be your approach before joining to the call?
## &
## Q. If you received a alert from OEM or Cron that DB/ASM is down. What will be your approach to resolve the issue?

**Ans:** 

Step 1: Login and check status of database if it is up or down.

Step 2: Check alertlog.

Step 3: Check Listener Status

Step 4: Check Deadlock.

Step 5: Check Long Running Transactions (LRTs)

Step 6: Check Load on DB server

Step 7: Check Tablespace utilization

Step 8: Check Recovery Area utilization

Step 9: Check ASM Diskgroup utilization

Step 10: Check Filesystem utilization

Step 11: Check Blocking session.

## Q. What do you mean by Snapshot too Old error? ORA-01555?

**Ans:** https://asrblogger.com/undo-tablespace-ora-01555-snapshot-too-old-error/

## Q. What is your day to day life activity as DBA?
## &
## Q. What is the roles and responsibilities as a DBA?

<img width="1477" height="957" alt="image" src="https://github.com/user-attachments/assets/79ecc933-7157-4273-b538-d192013d59b1" />

<img width="1648" height="997" alt="image" src="https://github.com/user-attachments/assets/3b5b857a-1294-4ddf-b727-3631cac587c3" />

## Q. How to increase efficiency of Database using RMAN Incremental backup?
## &
## Q. How to increase efficiency of Database using expdp/impdp?