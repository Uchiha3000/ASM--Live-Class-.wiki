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

