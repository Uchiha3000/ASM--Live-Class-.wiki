# FRA Utilization Concept & Cron setup for Archive deletion

## 1. What is FRA (Fast Recovery Area)?

Ans: The Fast Recovery Area (FRA) is a centralized storage location in Oracle used for recovery-related files such as:

Archived Redo Logs (Archivelogs)
Flashback Logs
RMAN Backups
Control File Copies

FRA helps automate backup and recovery management, but if it gets full, the database can hang because it cannot generate new archive logs.

## 2. FRA Utilization Concept

FRA utilization refers to how much space is used vs allocated in the recovery area.

### How to Check FRA Usage

code: 
```
SELECT NAME,
       ROUND(SPACE_LIMIT / 1048576 / 1024 ) SPACE_LIMIT_GB,
       ROUND(SPACE_USED / 1048576 /1024 ) SPACE_USED_GB,
       ROUND(SPACE_LIMIT / 1048576 / 1024 ) - ROUND(SPACE_USED / 1048576 /1024 ) SPACE_USABLE_GB,
       CEIL(((SPACE_USED / 1048576) * 100) / (SPACE_LIMIT / 1048576)) PRC_USED
FROM V$RECOVERY_FILE_DEST;
```

This query shows:

* Total FRA allocated space
* Used space
* Free/usable space
* Percentage used

### How to do a simple FRA check?

code: 
```
SELECT SPACE_USED/1024/1024/1024 "SPACE_USED(GB)",
       SPACE_LIMIT/1024/1024/1024 "SPACE_LIMIT(GB)"
FROM V$RECOVERY_FILE_DEST;
```

FRA stores critical recovery files, so monitoring usage is essential to avoid outages.

## 3. Archivelog Generation & Size Monitoring

Archivelogs consume the major portion of FRA, so tracking their size is critical.

### Check Archivelog Size
```
SELECT
    THREAD#,
    SEQUENCE#,
    FIRST_TIME,
    COMPLETION_TIME,
    BLOCKS,
    BLOCK_SIZE,
    BLOCKS * BLOCK_SIZE / 1024 / 1024 AS SIZE_MB
FROM V$ARCHIVED_LOG
ORDER BY COMPLETION_TIME DESC;
```

### Daily Archivelog Size

```
SELECT
    TO_CHAR(COMPLETION_TIME, 'YYYY-MM-DD') AS ARCHIVELOG_DATE,
    SUM(BLOCKS * BLOCK_SIZE) / 1024 / 1024 AS SIZE_MB
FROM V$ARCHIVED_LOG
GROUP BY TO_CHAR(COMPLETION_TIME, 'YYYY-MM-DD')
ORDER BY ARCHIVELOG_DATE DESC;
```

This helps estimate daily archive generation and plan FRA sizing.

## 4. Why Archive Deletion is Required?

FRA fills up quickly due to continuous archivelog generation

If FRA is full:

1. Database may freeze

2. Log switching stops

Best practice:

* Backup archivelogs using RMAN.

* Delete old logs based on retention policy.


##  5. Archive Deletion Using RMAN

###  How to manually delete archive log older than 2 days?

code:
```
DELETE ARCHIVELOG ALL COMPLETED BEFORE 'SYSDATE-2';
```


###  Safe Deletion (Recommended)
```
DELETE ARCHIVELOG ALL COMPLETED BEFORE 'SYSDATE-2' BACKED UP 1 TIMES TO DISK;
```

Ensures logs are deleted only after backup

##  6. Automating with Cron Job

Step 1: Create RMAN Script
code: 
```
vi delete_archivelog.rman
```

code:
```
RUN {
  CROSSCHECK ARCHIVELOG ALL;
  DELETE NOPROMPT ARCHIVELOG ALL COMPLETED BEFORE 'SYSDATE-2';
}
```

Step 2: Create Shell Script

code: `vi delete_archivelog.sh`

code: 
```
#!/bin/bash

export ORACLE_SID=your_sid
export ORACLE_HOME=/path/to/oracle_home
export PATH=$ORACLE_HOME/bin:$PATH

rman target / <<EOF
@/path/to/delete_archivelog.rman
EXIT;
EOF
```

chmod +x delete_archivelog.sh
📅 Step 3: Schedule Cron Job
crontab -e

Example: Run daily at 2 AM

0 2 * * * /path/to/delete_archivelog.sh >> /path/to/logfile.log 2>&1
🔹 7. Best Practices
Monitor FRA usage daily
Maintain proper RMAN retention policy
Always backup before deletion
Size FRA based on:
Daily archivelog generation
Backup frequency
Flashback retention