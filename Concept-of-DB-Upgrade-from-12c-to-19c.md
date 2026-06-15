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

<img width="802" height="572" alt="image" src="https://github.com/user-attachments/assets/1aa37406-afd3-4e41-b541-ac1cd55cf918" />

We have 19c binaries installed in "/u01/app/oracle/product/19.0.0/dbhome_1"

### DB Upgradation Steps:-

Step 9: Creating a directory where all the logs will be kept, for checking and validating in u01.

code: cd /u01

code: mkdir upgrade_to_19c

code: cd upgrade_to_19c

<img width="620" height="127" alt="image" src="https://github.com/user-attachments/assets/eafd51b0-67df-4a4d-b9c2-d51a4a5443f4" />

Step 10: Find the autoupgrade.jar utility file location.

code: find /u01 -name autoupgr*.jar

<img width="741" height="103" alt="image" src="https://github.com/user-attachments/assets/d26e4c45-32bb-44ee-b0d4-4f9f2ca981e6" />

This is the location of autoupgrade.jar utility **"/u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar"**

Step 11: This autoupgrade.jar will only run via java, so let's check if our system has any intact java version.

code: java -version

<img width="650" height="118" alt="image" src="https://github.com/user-attachments/assets/9c3641b8-e919-4758-8acd-e3fa25bd8a99" />

SO we have a Java version 1.8.0_262, which is good because now we don't have to perform the additional steps to download and install Java. 

Step 12: Now we will run the autoupgrade.jar utility, but we still require a configuration file named **"config"** that will have all the details of the configuration and we can start the database upgradation. It should be present in "/u01/upgrade_to_19c/"

code: java -jar /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -create_sample_file config

<img width="1469" height="60" alt="image" src="https://github.com/user-attachments/assets/209b3fd7-330c-47a3-b358-9a3e4792c71c" />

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

<img width="721" height="470" alt="image" src="https://github.com/user-attachments/assets/14a7a668-95a3-40bf-92af-e5b0a9d3bc30" />

Code for finding instance: `show parameter name`

<img width="1125" height="520" alt="image" src="https://github.com/user-attachments/assets/3c41aac5-6578-4a3a-899e-de786f6b893d" />

Code for source home and target home: `cat /etc/oratab`

<img width="867" height="584" alt="image" src="https://github.com/user-attachments/assets/c745f7bf-3560-4a55-b45d-34f7441f5648" />

Code for hostname: `hostname`

<img width="321" height="121" alt="image" src="https://github.com/user-attachments/assets/453d21e5-1d65-4b88-9138-e0ba61cce6fc" />

Step 15: Performing modes of upgradation.

##### Analyze mode:

In this mode the autoupgrade.jar utility that is in **"/u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar"** will read the configuration file **"/u01/upgrade_to_19c/ZOHO.cfg"**

code: 
```
java -jar /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -config /u01/upgrade_to_19c/ZOHO.cfg -mode ANALYZE
```

<img width="1532" height="180" alt="image" src="https://github.com/user-attachments/assets/a777cde0-929f-46b7-b304-a8fcbbf0f047" />

##### Fixups mode:

code: 
```
java -jar /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -config /u01/upgrade_to_19c/ZOHO.cfg -mode FIXUPS
```
<img width="1515" height="372" alt="image" src="https://github.com/user-attachments/assets/39b41f92-1572-44c3-9bae-29234e5551df" />

<img width="946" height="617" alt="image" src="https://github.com/user-attachments/assets/38d7cab0-2ad0-4a78-8042-c30036e7cdac" />

No errors found, and job completed.

##### Deploy mode:

code: 
```
java -jar /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -config /u01/upgrade_to_19c/ZOHO.cfg -mode DEPLOY
```

<img width="1573" height="942" alt="image" src="https://github.com/user-attachments/assets/9ec8c0c2-8c43-4432-bb65-6e088597af2b" />

### Error:

<img width="1637" height="317" alt="image" src="https://github.com/user-attachments/assets/c72156a4-7620-4665-a5f3-583792ff2c55" />

