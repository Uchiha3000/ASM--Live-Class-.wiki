# Backup Policy & Cron setup for Backup

## What is RMAN backup automation and why is it needed?

**Ans:** In real-world environments, manually triggering Oracle database backups is not practical. Automation ensures:

* Regular and consistent backups
* Reduced human error
* Better recovery readiness
* Scheduling during off-peak hours

Using shell scripts and cron jobs, RMAN backups can run automatically without manual intervention.


## How do you create an automatic RMAN backup?

**Ans:** 

Step 1: Create a dedicated RMAN directory to store Backup files, RMAN logs and Backup scripts.

code: mkdir -p /u01/rman

<img width="504" height="101" alt="image" src="https://github.com/user-attachments/assets/311aec91-31d0-40d1-870b-3473f1e0f2d1" />


Step 2: Create a shell script file.

code: vi /u01/rman/full_backup.sh

<img width="528" height="91" alt="image" src="https://github.com/user-attachments/assets/401890ad-edd7-477f-81df-5e62aefa240e" />

Step 3: Inside script write this.

code:
```
export ORACLE_SID=asrblg
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=$ORACLE_BASE/product/19/db
export PATH=/usr/sbin:$PATH
export PATH=$ORACLE_HOME/bin:$PATH
 
rman target / nocatalog log=/u01/rman/RMAN_backup.log &lt;&lt; EOF
 
run
{
allocate channel ch1 device type disk;
allocate channel ch2 device type disk;
allocate channel ch3 device type disk;
allocate channel ch4 device type disk;
sql ‘ALTER SYSTEM ARCHIVE LOG CURRENT’;
configure retention policy to recovery window of 5 days;
CONFIGURE DEVICE TYPE DISK BACKUP TYPE TO COMPRESSED BACKUPSET PARALLELISM 4;
CROSSCHECK BACKUP DEVICE TYPE DISK;
CROSSCHECK ARCHIVELOG ALL;
delete noprompt archivelog all backed up 1 times to device type disk;
backup incremental level 0 as compressed backupset database archivelog all tag weekly_Full_backup delete input;
DELETE NOPROMPT OBSOLETE;
DELETE NOPROMPT EXPIRED BACKUP;
release channel ch1;
release channel ch2;
release channel ch3;
release channel ch4;
}
EOF
```

<img width="1348" height="931" alt="image" src="https://github.com/user-attachments/assets/5ff14006-d494-4c48-82b5-794226d449b1" />

Step 4: Give execute permissions on the shell script.

code: chmod 775 /u01/rman/full_backup.sh

<img width="633" height="108" alt="image" src="https://github.com/user-attachments/assets/19216a7f-e864-4b89-b318-7a933962b80c" />

Step 5: Now we schedule the backup under the crontab. For example, we are scheduling backup to trigger at 2 am and 8 pm every day.

code: crontab -e (For opening a crontab)

code: 00 02,20 * * * /u01/rman/full_backup.sh (Inside crontab)

<img width="1111" height="934" alt="image" src="https://github.com/user-attachments/assets/d4f97c4c-ff39-4aa1-8a05-3820921e9b2d" />

Step 6: Check cron tab task.

code: crontab -l

<img width="466" height="142" alt="image" src="https://github.com/user-attachments/assets/8c2bef1f-7e6c-4ce7-b10e-6ee085d368cf" />

