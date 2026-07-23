# Concept of DB Upgrade from 12c to 19c

## Upgradation

There are two types of upgradation:-

1. Hardware Upgradation

2. Software Upgradation

Hardware upgradation includes OS, Storage, Application and DB team.

Software Upgradation:-
 
  Oracle Database Upgradation: 8i--> 9i--> 10g--> 11g--> 12c--> 18c--> 19c--> 21d--> 23ai--> 26ai--> cloud
  g stands for grid, c stands for cloud, i stands for internet

## Why should 12c be upgraded to 19c? / Why is DB upgradation required?

Ans:

* To get new features
* Cloud Services
* Security
* Performance
* Oracle Support
* Cost effective


## What is Oracle support?

[Oracle Support](https://support.oracle.com/?utm_source=chatgpt.com) is Oracle’s official help and maintenance service for Oracle products. It provides technical assistance, patches, updates, troubleshooting documents, and direct support from Oracle engineers.

Organizations using Oracle Database purchase Oracle Support so their databases remain secure, stable, and updated.

Suppose a company has 11g database, and suppose the control file has been deleted somehow, now none of the company teams and engineers (i.e. DBA, Senior DBA, Solution Architect, Technical Engineers) has been able to resolve the issue. Then the company ask support from Oracle to resolve these issue, from Oracle their software engineers and designers will come and resolve the issue. This is why company pays Oracle lakhs and crores of rupees for oracle support. 

But the thing to remember is each version of the Database has a specific date for oracle support. For example, 11g database will not receive Oracle support after 2019, 12c till 2019, 19c till 2030, 23ai till 2033. So if a 11g database crashes after 2019 and the company can't resolve the issue, then oracle support will not be provided. So, it is important we upgrade out Database before Oracle Support's expiry date runs out for that version of the Oracle Database. Even after expiration of Oracle Support of that DB version, oracle will resolve that issue but it will charge more money than the license of the DB itself.

_**So it is better and safer to upgrade Oracle DB before Oracle support for that DB version expires**_.

<img width="1720" height="1028" alt="image" src="https://github.com/user-attachments/assets/ca65c612-f16d-4ece-a7f7-74bdb6a19646" />

## Difference between Upgradation and Migration?

Upgradation:- 

1. When we just upgrade the software that is known as Upgradation.

2. Suppose we have a configuration, where OS is 7.1 LINUX, Oracle DB version is 12c, Storage is HDD or SSD and server is Server 1. After upgradation only Oracle DB version will change from 12c to 19c, the rest will remain the same.

3. Upgradation can happen on a homogenous system, i.e. same software, same hardware, etc.

4. We can say our, Database is upgrading from 11g to 19c or 12c to 19c.

Migration:-

1. When we just upgrade both the software and hardware that is known as Migration.

2. Suppose we have a configuration, where OS is 7.1 LINUX, Oracle DB version is 19c, Storage is HDD or SSD and server is Server 1. After migration the OS will change from 7.1 LINUX to Ubuntu/Redhat 9.5, from Oracle DB version 19c to PostgreSQL 17, storage will change from HDD/SSD to SSD (advanced), and server 1 will change to server 2. 

3. Migration can happen on a heterogenous platform, i.e. OS, Database, and hardware can be different.

4. For migrating our Database, we can say, Oracle to MySQL, Oracle to MSSQL, Oracle to MongoDB, Oracle to Postgres. We are changing the database itself.
   We can even say that we were running our server on on-premises VM, and migrating to OCI or Azure or Aws or any cloud service. 

<img width="1918" height="985" alt="image" src="https://github.com/user-attachments/assets/24e119a9-fff6-4088-bc5f-6b3a66effa25" />

<img width="1721" height="1085" alt="image" src="https://github.com/user-attachments/assets/30a1c64b-4e0b-49b8-90e0-046a790f3668" />

| Feature | Migration | Upgradation (Upgrade) |
|---|---|---|
| Meaning | Moving a system/database from one environment to another | Updating the existing software to a newer version |
| Main Purpose | Change platform, server, OS, cloud, or architecture | Get new features, fixes, and security updates |
| Version Change | May or may not change | Usually changes to a higher version |
| Hardware/OS Change | Common | Not necessary |
| Data Movement | Usually required | Usually not required |
| Complexity | Often higher | Usually simpler |
| Example | Moving database from Linux server to cloud | Upgrading Oracle 12c to Oracle 19c |
| Downtime | Can be high depending on migration type | Usually lower compared to migration |
| Risk Level | Higher due to environment change | Lower if properly planned |
| Tools Commonly Used | Data Pump, RMAN, GoldenGate, Transportable Tablespaces | DBUA, AutoUpgrade, OPatch |
| Purpose in Business | Infrastructure modernization | Software maintenance and support |

## Differentiate between SQL and NoSQL?

| SQL Database | NoSQL Database |
|---|---|
| A relational database that stores data in tables using structured schema and SQL language. | A non-relational database that stores data in flexible formats like documents, key-value, graph, or columns. |
| Example: MySQL, Oracle Database, PostgreSQL | Example: MongoDB, Cassandra, Redis |

## What are all the ways to do upgradation?

1. Autoupgrade: It is a utility tool that upgrades the database manually.

2. DBUA: It is a GUI (Graphical User Interface) prompt. It is mainly avoided because upgradation is a complex and important process. If the process gets stuck in between then, it will take 2-3 days to resolve the issue. 

### _**(In industry Autoupgrade is used.)**_ 

<img width="1918" height="500" alt="image" src="https://github.com/user-attachments/assets/785779e8-ea6b-44cf-acac-1e3a725deae5" />

## Autoupgrade

Suppose we have a database named orcl, it is running on the DB version 12CR1. It has binaries of 12CR1 daabase in **"/u01/app/oracle/product/12.2.0/dbhome_1"**. Now to upgrade the Database server from 12CR1 to 19c, we need to install 19c binaries in a different directory **"/u01/app/oracle/product/19.0.0/db"**. After this we can upgrade the database server from 12CR1 to 19c via the _**autoupgrade.jar**_ utility.

## Upgrading 12cR2 database named ZOHO to 19c.

Step 1: Set the ZOHO database environment and startup the database.

code: `. oraenv`

code: ZOHO

code: `sqlplus / as sysdba`

code: startup

<img width="736" height="218" alt="image" src="https://github.com/user-attachments/assets/b95f3fb8-6a1a-469d-936d-7b94e52f1433" />
<img width="755" height="205" alt="image" src="https://github.com/user-attachments/assets/1826eb24-3a16-4a4f-9115-e2a8f40cc7f7" />

Step 2: Check the database version using "v$version" view.

code: select banner from v$version;

<img width="913" height="252" alt="image" src="https://github.com/user-attachments/assets/a7a87fb5-6d2d-4334-8874-21c743859f9a" />

Step 3: Now create a user named Dipesh, he should have the select privilege of table from another user.

code: create user u1 identified by oracle account unlock;

code: grant resource, connect, dba to u1;

code: conn u1/oracle

<img width="594" height="206" alt="image" src="https://github.com/user-attachments/assets/f1701ac7-f14b-41b5-acfd-e3057bfaf8ea" />

code: 
```
create table scott_test
    (
    id number,
    description varchar2(50)
    );
```

<img width="446" height="165" alt="image" src="https://github.com/user-attachments/assets/62d90517-60ee-451e-9857-8a3ec752c3fb" />

_**Now adding same rows 1000 times in scott_test table.**_ 

code:
```
 INSERT /*+ APPEND */ INTO scott_test
SELECT level,
       'Description for ' || level
FROM dual
CONNECT BY level <= 10000;
```

code: commit;

<img width="509" height="243" alt="image" src="https://github.com/user-attachments/assets/6457f328-8b72-46ad-a099-ee958dd41270" />

_**Check if the rows has been properly added or not.**_

code: select count(id) from scott_test;

<img width="460" height="125" alt="image" src="https://github.com/user-attachments/assets/9d779d3e-e72a-4639-95f5-a71710ade27b" />

code: show user;

<img width="230" height="52" alt="image" src="https://github.com/user-attachments/assets/27f87ee1-795e-4bf0-9911-b496f932f52a" />


_**Connect to sys user and create user dipesh.**_

code: conn / as sysdba

code: create user dipesh identified by oracle account unlock;

_**Give permission of create session and select to dipesh user.**_

code: grant create session to dipesh;

<img width="644" height="337" alt="image" src="https://github.com/user-attachments/assets/d79d7d69-709a-443b-8b6b-16d01e9fd26b" />

code: 
```
grant select on u1.scott_test to dipesh;
```
<img width="483" height="84" alt="image" src="https://github.com/user-attachments/assets/901f41ce-3e61-4daf-b9c9-fbadb98b14bb" />

_**Check the user, if sys user then connect to dipesh user and select the table scott_test from u1 user.**_
 
code: show user;

code: conn dipesh/oracle 

code: select * from u1.scott_test;

<img width="677" height="424" alt="image" src="https://github.com/user-attachments/assets/fb1dd7f4-f47d-49c3-8c06-deb0b8ee1b72" />

<img width="751" height="430" alt="image" src="https://github.com/user-attachments/assets/307569c9-88d1-4194-ace9-3826747a7d82" />

Step 4: Pre-requisites check.

Checking if there are any invalid objects error coming or not.

code: conn / as sysdba

code: @$ORACLE_HOME/rdbms/admin/utlrp.sql

_**(Run utlrp.sql twice)**_

<img width="1069" height="944" alt="image" src="https://github.com/user-attachments/assets/b0aa16a3-fa2e-49eb-a679-727f471ff1aa" />

<img width="988" height="920" alt="image" src="https://github.com/user-attachments/assets/95263f3b-763f-4ae0-9a6f-f405af78a593" />

#### [Note: There are no invalid object error coming, right now. But even if 40-50 invalid objects error comes don't worry about it. The only time to worry is when sys or sysyem users invalid objects error comes. Then it becomes a problem. Then the only way forward to upgradation is to resolve or troubleshoot those issues first. ]

code: select count(*) from dba_objects where status='INVALID';

<img width="662" height="157" alt="image" src="https://github.com/user-attachments/assets/392a5629-6f23-411f-ad8c-e432390009ef" />

Step 5: **Purging of Recycle bin:** 

#### Why is it necessary to purge the recycle bin before Upgradation?

It is necessary, suppose we delete a table and 5 objects of the 12c database. The table and objects are then moved to the recycle bin. Now, when upgrading the 12c database to 19c or another version, all the database objects and tables get upgraded as well, except for the objects stored in the recycle bin, which don't get upgraded. 

_**So it is necessary to empty the recycle bin before upgrading the database, otherwise they will create problems during the Upgradation.**_

So check the recycle bin, and even if it is empty, still purge the recycle bin _**twice**_.

code: SELECT COUNT(*) FROM DBA_RECYCLEBIN;

code: PURGE DBA_RECYCLEBIN;

code: PURGE DBA_RECYCLEBIN;

<img width="523" height="322" alt="image" src="https://github.com/user-attachments/assets/fe81897f-edcc-4836-bbbd-ba3581239d92" />

Step 6: Now we find out the data files or the filesystem of ZOHO database. We can find out by finding the spfile.

code: show parameter spfile;

<img width="877" height="175" alt="image" src="https://github.com/user-attachments/assets/df23a642-3765-4df3-a103-e63b75938d21" />

### Prerequisites:-

Step 7: Check if your oracle linux version is above 7.7

code: cat /etc/os-release

<img width="560" height="425" alt="image" src="https://github.com/user-attachments/assets/e552d97d-8375-481e-8c58-8cfa2b1bc31c" />

We have Oracle Linux version 7.9

Step 8: Check that your 19c binaries are installed in your system.

code: cat /etc/oratab

<img width="898" height="535" alt="image" src="https://github.com/user-attachments/assets/4f19b959-4a15-4fd7-93e8-bb5af23da2d0" />

We have 19c binaries installed in "/u01/app/oracle/product/19.0.0/dbhome_1"

### DB Upgradation Steps:-

Step 9: Creating a directory where all the logs will be kept, for checking and validating in u01.

code: cd /u02

code: mkdir upgrade_to_19c

code: cd upgrade_to_19c

<img width="505" height="120" alt="image" src="https://github.com/user-attachments/assets/f971d978-8cda-4d6a-866b-5142bea486d4" />

Step 10: Find the autoupgrade.jar utility file location.

code: find /u02 -name autoupgr*.jar

<img width="697" height="77" alt="image" src="https://github.com/user-attachments/assets/23a143ca-e6a3-47d1-b6c8-4f0690a48ee9" />

This is the location of autoupgrade.jar utility **"/u02/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar"**

Step 11: This autoupgrade.jar will only run via java, so let's check if our system has any intact java version.

code: java -version

<img width="650" height="118" alt="image" src="https://github.com/user-attachments/assets/9c3641b8-e919-4758-8acd-e3fa25bd8a99" />

SO we have a Java version 1.8.0_262, which is good because now we don't have to perform the additional steps to download and install Java. 

Step 12: Now we will run the autoupgrade.jar utility, but we still require a configuration file named **"config"** that will have all the details of the configuration and we can start the database upgradation. It should be present in "/u01/upgrade_to_19c/"

code: java -jar /u02/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -create_sample_file config

<img width="1438" height="67" alt="image" src="https://github.com/user-attachments/assets/662a92ec-ee90-44ff-b449-135572d16903" />

Step 13: Lets check if the configuration file has been made or not.

code: ls -ltrh

<img width="690" height="124" alt="image" src="https://github.com/user-attachments/assets/fdb63c9b-e9c4-4839-afdd-fb3259ece66b" />

So our configuration file is made it is named as **"sample_config.cfg"**. Now let's rename it as ZOHO.cfg.

code: mv sample_config.cfg ZOHO.cfg

<img width="657" height="125" alt="image" src="https://github.com/user-attachments/assets/53beaf9f-6784-49fe-b85e-c6ae3b5d79d1" />

Step 14: Now we make changes inside ZOHO.cfg, by making entries in it. 

code: vi ZOHO.cfg

<img width="970" height="861" alt="image" src="https://github.com/user-attachments/assets/94913220-77a0-42ad-8a96-37897e611c2e" />

#### _**See this Database number 1 and 2 these tells us that using Autouprade utility we can upgrade multiple database at the same time. Unlike DBUA where we can only upgrade one database at a time.**_

<img width="863" height="525" alt="image" src="https://github.com/user-attachments/assets/c03018d7-b1bb-41af-af61-e3ba5b3779ce" />

Understanding **global.autoupg_log_dir, upg1.dbname, upg1.source_home, upg1.target_home, upg1.sid, upg1.log_dir, upg1.upgrade_node**

**global.autoupg_log_dir:** This is a log directory, that stores all logs that are created during upgradation.

**upg1.dbname:** The database name which is about to get upgraded

**upg1.log_dir:** If instance-wise any log is created then it is stored here in this directory. 

**upg1.sid:** The instance name of the database we are going to upgrade.

**upg1.source_home:** This is the dbhome_1 or home location of the database we are going to updrade.

**upg1.target_home:** Home location where out 19c binaries are stored.

**upg1.upgrade_node:** It is the host name.

These are all the changes I have made in ZOHO.cfg.

<img width="725" height="447" alt="image" src="https://github.com/user-attachments/assets/f6bbd4eb-bae5-486f-87f0-8dac154a7052" />

Code for finding instance: `show parameter name`

<img width="1125" height="520" alt="image" src="https://github.com/user-attachments/assets/3c41aac5-6578-4a3a-899e-de786f6b893d" />

Code for source home and target home: `cat /etc/oratab`

<img width="898" height="535" alt="image" src="https://github.com/user-attachments/assets/487e799e-044f-43a5-8e30-adc36b601e27" />

Code for hostname: `hostname`

<img width="321" height="121" alt="image" src="https://github.com/user-attachments/assets/453d21e5-1d65-4b88-9138-e0ba61cce6fc" />

Step 15: Performing modes of upgradation. There are three modes of upgradation analyze, fixup and deploy. In this mode  the system automatically performs job. But as a DBA it is our job to check if all the jobs are executing properly or if they are encountering errors. 

So to check jobs code: ``lsj`` it stands for lists of job.

Now from this lsj command we will get job number or id, now we can check the job status via this command ``status -job <job_id>``

<img width="982" height="382" alt="image" src="https://github.com/user-attachments/assets/fd26fd5b-e26b-4017-ba07-86033921ec20" />


##### Analyze mode:

It performs a read only pre-upgrade analysis of databases before upgrade and detects any issues which may prevent the successful completion of upgradation.it should be run in the source database like normal operations.

In this mode the autoupgrade.jar utility that is in **"/u02/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar"** will read the configuration file **"/u02/upgrade_to_19c/ZOHO.cfg"**

code: 
```
java -jar /u02/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -config /u02/upgrade_to_19c/ZOHO.cfg -mode ANALYZE
```

<img width="1542" height="362" alt="image" src="https://github.com/user-attachments/assets/3bb47c4d-adc0-45b9-8e17-98b46396b007" />

##### Fixups mode:

In Fixups mode it checks the same as it has done in the analyze mode, so that it can identify issues that require fixing. In Fixup Mode, the AutoUpgrade utility detects and identifies both fixes that require manual intervention and the AutoUpgrade utility can clear the fixups during upgrade.

code: 
```
java -jar /u02/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -config /u02/upgrade_to_19c/ZOHO.cfg -mode FIXUPS
```
<img width="1537" height="832" alt="image" src="https://github.com/user-attachments/assets/d080deea-7a6a-427c-8a45-0125381315fe" />

<img width="658" height="255" alt="image" src="https://github.com/user-attachments/assets/6a56297b-23f4-432f-8fcc-08cf816decc6" />

No errors found, and the job completed.

##### Deploy mode:

In deploy mode it confirms that our database has been successfully upgraded and it copies the sqlnet.ora, listener.ora, tnsnames.ora from source to target home.

Before running the Deploy mode make sure to run the database alert log and job id error log. We open them to monitor and check if there is any errors during upgradation.

code: 
```
java -jar /u02/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -config /u02/upgrade_to_19c/ZOHO.cfg -mode DEPLOY
```

<img width="1573" height="942" alt="image" src="https://github.com/user-attachments/assets/9ec8c0c2-8c43-4432-bb65-6e088597af2b" />

<img width="852" height="163" alt="image" src="https://github.com/user-attachments/assets/78f8962d-383d-4d3b-beaf-79fb7d8e3411" />

After Deploy mode is initiated, the first step it takes is creating **GRP**. After the creation of GRP comes the **PRECHECKS** and next is **FIXUPS**. Then comes DRAIN mode in this step the Database shutsdown and starts back up automatically, so when DB is up again, it is in UPGADE mode. This DRAIN process will repeat for 2 or more time. Next comes DBUPGRADE mode.

**********************************************************************************************************************************************************************************
### Error:

<img width="1637" height="317" alt="image" src="https://github.com/user-attachments/assets/c72156a4-7620-4665-a5f3-583792ff2c55" />

When we encounter this error we change the FRA size to 16000 MB.

Step 1: Check the FRA size.

code:
```
show parameter reco
```

OR

code:
```
SHOW PARAMETER db_recovery_file_dest_size;
```

<img width="976" height="482" alt="image" src="https://github.com/user-attachments/assets/ae12c0ea-9cc7-45e2-ac11-cde50ec3cb55" />

See since the size is 8016 M the error is coming.

Step 2: We change the size of FRA to 16000 M.

code:
```
ALTER SYSTEM SET DB_RECOVERY_FILE_DEST_SIZE = 16000 M SCOPE=BOTH;
```

Step 3: Now check the FRA size again.

code:
```
SHOW PARAMETER db_recovery_file_dest_size;
```

<img width="930" height="477" alt="image" src="https://github.com/user-attachments/assets/7b187ac7-bd1b-4133-a5de-de3ef60215cb" />

Step 4: Remember to move the globals_log file from /u02/upgrade_to_19c to u01. It is done to avoid upgradation conflict. 

code:
```
 mv globals_log/ /u01
```


<img width="770" height="157" alt="image" src="https://github.com/user-attachments/assets/90c7eacc-42b4-4e11-b91c-fb3cdc275670" />

<img width="882" height="160" alt="image" src="https://github.com/user-attachments/assets/a8626222-62e5-4b12-9d66-ec5c86a2429f" />

<img width="755" height="171" alt="image" src="https://github.com/user-attachments/assets/bdbd5d65-f8d6-4cb4-9995-cf0b7a67d0d8" />

Step 5: Now start the process from analyze mode again.



## Step to perform to do upgradation without issue.

Step 1: Install a VM machine with more than 60GB space. Generally, it should be of 80 to 100GB. If you don't have a machine of 100 GB, don't worry. We can add a disk to add more space even if you don't have enough space. For more info check out the document. 


https://github.com/Uchiha3000/ASM--Live-Class-/wiki/Disk-Addition

Step 2: For more through documentation of upgradation check sirs blog.

https://asrblogger.com/12cr1-to-19c-upgradation-with-auto-upgrade-feature/

## What are the steps to check all the errors logs generated during the upgradation modes?

Ans: We have three modes of Upgradation analyze, fixups and deploy.

Step 1: Now once each mode is started their jobs and job id are generated like for Analyze the job id was 100.

Step 2: Go to this directory location.

code:
```
cd /u01/upgrade_to_19c/migratezoho_upgrade_logs/
```

Once here you can see directories of different job id are present here. So go here and you can see error logs of this job id 100 is stored here.

Step 3: Now do this command.

code:
```
tail -100f /u01/upgrade_to_19c/migratezoho_upgrade_logs/100/autoupgrade_err.log
```

## What is timezone upgradation?

**Ans:** This is a major step in upgradation. So lets check the timezone before the upgradation and after upgradation.

code:
```
SELECT DBMS_DST.get_latest_timezone_version FROM DUAL;
```

If after upgradation the time zone remains the same then we have to upgrade it manually. It sometimes happens due to a resource crunch.

Check the blog below to change the timezone manually-
"https://asrblogger.com/2000-2/"

## What is GRP?

**Ans:** It is a guaranteed restore point. It is a special restore point that guarantees that DB can be restored till this specific point in time. Flashback logs are needed. It is generally created before big operaton for DB like DB upgrade and patches.

Suppose you have a GRP at 12 pm, now in 1:00 pm your DB upgradation has started and in 1:30 pm it ran into a problem, so this GRP allows us to restore and take the DB state back when GRP was created that is 12pm. 

The only prerequisites for GRP is that flashback should be turned on, since keeping it on will create a number of logs. It is necessary because once the DB upgradation encounters an error, it will then backtrack the logs created by flashback to reach the GRP point where Database was healthy. These logs created by the fashback should be present in FRA or fast recovery area. So make sure that FRA has plenty of size for a 2TB production database the FRA size should be 200GB.

For example, I an assigned to do a DB upgradation from 9pm to 11pm, I have a GRP at 7:30 pm. Now suddenly at 10:30 pm, the DB ran into a problem, we have backup but to restore the database from backup will take plenty of time. That is when we use GRP, the database will backtrack the logs created by Flashback to 7:30 pm where GRP point is there and where Database is healthy.

_**Remember, a flashback should always be enable in the production layer.**_

<img width="987" height="680" alt="image" src="https://github.com/user-attachments/assets/721907b9-cbd3-4419-97bc-8546076a8cf4" />

<img width="1917" height="1085" alt="image" src="https://github.com/user-attachments/assets/66825266-7710-4462-8746-c1e3a3e922c1" />

## What is DRAN process? Why is it repeated?

**Ans:** DRAN stands for Data Recovery Advisor Analyzer. It is a background process, that supports DRA (DATA RECOVERY ADVISOR). DRAN is responsible for analyzing DB failures and problems; it also collects recovery information and helps Oracle determine the best way to recover the DB. It works with ADR and RMAN to make database recovery easier.

Suppose in Prefixs some parameters are changed in the spfile, so to make the parameters take effect, the DB has to be restarted again, that is why the first DRAN process is run.  In the next DRAN process, the DB starts in actual upgrade mode called **ALTER DATABASE OPEN_MIGRATE**. 

## What are the 4 modes of Upgradation?

**Ans:** They are:-

1. ANALYZE
2. FIXUPS
3. DEPLOY
4. UPGRADE

## Why have we not done UPGRADE mode?

**Ans:** We are upgrading 12c DB to 19c DB in the same server, so we don't need UPGRADE mode. DEPLOY mode is more than enough for that. But in case of actual migration where we are upgrading 12c DB from server 1 to 19c DB in another server, we need to run UPGRADE mode after DEPLOY mode. 
 
## What is Flashback?

**Ans:**

## What are the post check of upgradation?

Ans: After upgradation and the compilation step is complete, we must check the error log and upgradation logs within the directory of the deploy mode job ID, in my case, it is 102.

After upgradation, please check on if the DB is up a running or not. Do these commands.

code: ``ps -ef|grep pmon``

code: ``cat /etc/oratab``

Also set the environment and start the DB to check if the DB has been upgraded to 19c.

code: ``. oraenv``

code: ``prod``

code: ``sqlplus / as sysdba``

Also check if the timezone has been upgraded. It should be 32.

<img width="678" height="152" alt="image" src="https://github.com/user-attachments/assets/0d6d2d21-643f-4aa4-a05b-b7391cf477b5" />

<img width="720" height="497" alt="image" src="https://github.com/user-attachments/assets/9936c0b6-c850-4453-9e39-b37c494998f6" />

<img width="712" height="215" alt="image" src="https://github.com/user-attachments/assets/afa99a2c-f3e2-47ff-a797-2cdffd20d84f" />

<img width="477" height="130" alt="image" src="https://github.com/user-attachments/assets/000ca119-22b2-4108-ac13-77f4730673ac" />

## Post fixes of DB upgradation

Run the utlrp.sql file same as before.

code:
```
@$ORACLE_HOME/rdbms/admin/utlrp.sql
```

<img width="750" height="797" alt="image" src="https://github.com/user-attachments/assets/5c997671-3076-4662-a5c3-cf3bde8f6e99" />

<img width="818" height="795" alt="image" src="https://github.com/user-attachments/assets/5a4d66d0-06f2-4ffe-88de-4ba7ac27bbc0" />

Next we collects optimizer statistics for Oracle's data dictionary tables.

code:
```
EXEC DBMS_STATS.GATHER_DICTIONARY_STATS;
```

<img width="453" height="120" alt="image" src="https://github.com/user-attachments/assets/c4ff1ae7-ff7e-4f50-bb8c-98166eb09772" />

Now let's check the basic status and details of our newly upgraded 19c database.

code:
```
SELECT NAME,HOST_NAME,VERSION,OPEN_MODE FROM V$DATABASE,V$INSTANCE;
```

<img width="828" height="177" alt="image" src="https://github.com/user-attachments/assets/6f709a6d-8eb9-4c3d-bf8c-e2a2769f3078" />

## What should happen to the GRP after the completion of upgradation?

**Ans:** If upgradation is complete then drop it, but first lets check if it has been created before or not.

code:``select name from v$restore_point;``

Now go to the alert log file and check if it has been created or not.

code:
```
vi /u01/app/oracle/diag/rdbms/sha/sha/trace/alert_sha.log
```

Now, once inside the editor, find the GRP by searching for its name. Once you find it, check whether it was created and next it was dropped or not. 

If it was not dropped then drop it. 

code:
```
DROP RESTORE POINT AUTOUPGRADE_221145114461854_SHA;
```

DROP RESTORE POINT (Restore point name)

The GRP should be dropped because if not it will continue to create log file, which might take transaction space.

## Check compatible parameter

code:
```
sho parameter compatible
```

<img width="603" height="165" alt="image" src="https://github.com/user-attachments/assets/c6fc280d-67be-47d2-8d6d-acd2453b21c0" />
 
If it shows anthing other than 19.0.0 then we have to change it manually to 19.0.0

code:
```
alter system set compatible='19.0.0' scope=spfile;
```