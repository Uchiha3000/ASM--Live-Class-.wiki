# ASM Architecture Overview

## Disk Groups

It is a logical entity. It is a part of ASM, it comprises n number of disks which we get from the storage team. It is used to hold the database physical file.

* Organize and manage related disks.

* Consists of one or more physical disks.

## ASM instances 

An ASM instance is different from an Oracle DB instance.

* Responsible for managing the ASM disk groups.

* Each ASM instance operates independently.

* Associated with a specific database instance or group of instances.

## ASM Disk Mirroring
* Ensure data redundancy and fault tolerance.

* Achieved through redundancy levels defined at the disk group level, such as

1. Normal redundancy (2-way mirroring) or
2. High redundancy (3-way mirroring).
3. External (not use Oracle ASM mirroring)


## How to find out the redundancy types in disk groups?

Set up the ASM environment.

code: . oranev

code: +ASM

code:
```
asmcmd lsdg
```

<img width="1489" height="324" alt="image" src="https://github.com/user-attachments/assets/cb39b99c-2d9e-4d40-8e7a-76153455e08b" />

Both of our disk groups are EXTERNAL redundancy.


## How to find out he disk group locations?

code: . oranev

code: +ASM

code: sqlplus / as sysasm

code: show parameter

<img width="796" height="502" alt="image" src="https://github.com/user-attachments/assets/63040e71-36c2-4d0f-bb22-1ea8d6d16fa8" />

## If our diskgroup is not mounted can our Database start?

Ans: No, it won't start because we have spfile in the +DATA disk group. Here we can use this steps to find out where our spfile is located.

Open a new terminal.

code: . oranev

code: prod

code: sqlplus / as sysdba

code: show parameter spfile

<img width="827" height="431" alt="image" src="https://github.com/user-attachments/assets/2cad0bf8-7666-45fe-a3b3-912a36df6d49" />

See our spfile is in +DATA disk group so if we are dismounted from the diskgroup we can't start the database from spfile. I mean the database in nomount state searched for spfile, so if the diskgroup is dismounted the spfile can't be found to start the database completely. 
 

## How to dismount a diskgroup?

code: alter diskgroup FRA dismount force;

## How to mount a diskgroup?

code: alter diskgroup FRA mount;

<img width="892" height="409" alt="image" src="https://github.com/user-attachments/assets/82ebc306-1f0f-4e9a-80c1-0f667f46e4bd" />

## How to mount all diskgroups?

code: alter diskgroup mount all;

## What is the power limit in ASM?

code: Suppose in DATA diskgroup, we have a disk called "/dev/oracleasm/disks/sda1" which is of 15 Gb. If this disk is filled, then we add another disk called "/dev/oracleasm/disks/sdb1", which should also be of 15 Gb. Now the DATA diskgroup is og 30 GB, by following this process, we can increase the size of the diskgroup by 15 Gb  by adding multiple disks. 

Now, suppose in another diskgroup we are adding disks of 2T. Adding disks in diskgroup takes time, if the addition of these disks takes more time, then performance will degrade. So, why is performance degrading. It is because when we are adding disks, some resources are being occupied. Resources here are memory, CPU, etc. Some adding more disks means occupying more resources i.e. more memory is being allocated. So normal operations of the database is being impacted like select, update, or delete statements.

Here the power limit comes as our saviour. Suppose adding a 2T of disk in a diskgroup takes 30 minutes, so you have to monitor it for 30 minutes, but for some reason, you have to leave within 15 minutes, so we increase the power limit to 2, by doing this your new disk will be added in the diskgroup within 15 minutes. **By increasing the power limit, the time disk addition reduces.**

The power limit depends on CPU, if the CPU is 8 then the power limit should always be less than 8.

**Power limit < CPU**

<img width="1919" height="1084" alt="image" src="https://github.com/user-attachments/assets/6fcb421f-f62d-4db1-ab07-f63d6fdf1bb1" />

## ASM Database Architecture Overview

There are two types of ASM database:-

1. Single-instance Oracle Database

2. Multiple-instance Oracle Database

<img width="1919" height="1090" alt="image" src="https://github.com/user-attachments/assets/5d5d630e-f4d2-483b-b70c-3178178ab99e" />

In Single-instance Oracle Database we have 2 diskgroup DATA and FRA. These disk groups are connected to ASM instance i.e. the background processes and memory region. 

<img width="949" height="796" alt="image" src="https://github.com/user-attachments/assets/d3118242-05d6-48f7-a3c6-2117deb8b140" />

in Multiple-instance Oracle Database there are multiple instances which  means multiple background processes and memory regions, but they are all connected the same diskgroups which means they share the same data file, control file, and redo log file. So data file, control file, and redo log file will be present in DATA disk group and the archive logs and backup file will be in FRA disk group.

<img width="979" height="882" alt="image" src="https://github.com/user-attachments/assets/c732d6f9-f389-4965-a587-c6e2b0cb4a24" />
 
## How to create ASM Disk group?

Step 1: Log in to the ASM instance using SQL*Plus or ASM Configuration Assistant (ASMCA).

Step 2: Identify the disks to be included in the disk group.

Step 3: Ensure that the disks are discovered by ASM using the appropriate initialization parameters.

Step 4: Execute the CREATE DISKGROUP SQL statement or use ASMCA to create the disk group.

Step 5: Specify attributes such as redundancy level, striping, and disk group name during creation.

Step 6: Monitor the creation process and verify the successful creation of the disk group.

<img width="1811" height="1058" alt="image" src="https://github.com/user-attachments/assets/304f7dfc-bd54-416e-947b-b240a5eb7e8f" />

## ASM instance configuration

<img width="1919" height="1083" alt="image" src="https://github.com/user-attachments/assets/770fc64c-70ff-4278-9bcf-9e0f4e837dcd" />

## Redundancy 

Disk redundancy means keeping extra copies of data on different disks so that if one disk fails, your data is still safe.

There are different types of redundancy:-

1. External

👉 No copies made by Oracle

* * Only 1 copy of data
* * Depends on hardware (RAID)

💥 If disk fails → data lost ❌

<img width="658" height="711" alt="image" src="https://github.com/user-attachments/assets/c2d0449c-31fe-437a-aab1-c39f942245ab" />

2. Normal Redundancy (2-way mirroring)

👉 Oracle keeps 2 copies

* * Copy 1 → Disk A
* * Copy 2 → Disk B

<img width="1087" height="717" alt="image" src="https://github.com/user-attachments/assets/0e7caf5a-ac9a-4c2d-ba48-58fa1192f08d" />

💥 If one disk fails → data safe ✅

3. High Redundancy (3-way mirroring)

👉 Oracle keeps 3 copies

* * Copy 1 → Disk A
* * Copy 2 → Disk B
* * Copy 3 → Disk C

💥 Even if 2 disks fail → data safe ✅

<img width="1919" height="1070" alt="image" src="https://github.com/user-attachments/assets/8be94971-42e8-456e-8b73-90c1e6249181" />

4. Flex

It means that instead of setting one fixed redundancy for the whole disk group, you can control redundancy at a finer level (file/database level).

There are many files on the servers, if we have Flex redundancy, then **Oracle ASM** will decide which files are more critical than the other and will make multiple copies based on that. For example, backup files, temp files are less critical so it will keep only 1 copy, whereas password file is more critical so it will keep 2 copies. Data file and control files are extremely critical so ASM will keep 3 copies. So Oracle ASM will decide which 

<img width="1077" height="1083" alt="image" src="https://github.com/user-attachments/assets/20ff365e-6d12-4deb-b567-9e683e690247" />

## What is rebalancing in oracle ASM?

**Ans:** Suppose in a DATA diskgroup we have a disk of 15 gb that is 90% full. We add another disk  of 15 Gb, now the 90% full space in disk 1 will share its storage with disk 2, which leads to both disks being 45% full. You add another new disk in the disk group now each of the 3 disks is now 30% full. So adding or removing of disks from a diskgroup leads to the distribution of data across all the disks.

In case of data file once a data file is 100% full, only then is another data file added, so it is unlike ASM where we can add or remove disk whenever we want, and the used space is distributed evenly. In the data file, there is no space distribution. The space distribution in diskgroup is done by Oracle Internal Mechanism. **This sharing of space in diskgroup, by adding or removing a disk, is called Rebalancing.**

## Mouting and Dismounting of Disk Group

<img width="1919" height="1081" alt="image" src="https://github.com/user-attachments/assets/ad4a5dc3-7843-4b8a-bca1-672e5d5ce1fd" />

## Dropping Disk Groups

<img width="1882" height="1085" alt="image" src="https://github.com/user-attachments/assets/32b5e0eb-5e2d-4b74-b6c2-9c1b0e344efc" />

**Note:** _There are a few things to remember when performing drop, delete, or truncate operations. Always make sure you take permissions from your seniors or make sure they know you are about to perform these operations. Also, whatever you are dropping or deleting, make sure to take backup of it, because once you dropped it there is no way to recovering it without backup._

## How to check a list of datafiles?

code: desc dba_data_files

<img width="773" height="344" alt="image" src="https://github.com/user-attachments/assets/684195af-4b74-4fab-bc08-7c176796ed89" />

code: col  FILE_NAME for a50    

code: set line 200

code: select FILE_NAME, TABLESPACE_NAME, bytes/1024/1024 mb from dba_data_files;

<img width="928" height="248" alt="image" src="https://github.com/user-attachments/assets/a9893c4a-6df8-414d-819a-8ec431ea9927" />

## How to add a datafile in the users tablespace?

code: alter tablespace USERS add datafile '+DATA' size 100M;

<img width="611" height="68" alt="image" src="https://github.com/user-attachments/assets/e9f9a90c-59ec-4422-ba3a-3e993dcf933d" />

[Note: Always use +DATA and not just DATA, because if we use just DATA then it will create the datafile in /u01 directory.

<img width="1049" height="256" alt="image" src="https://github.com/user-attachments/assets/2699e07a-62d0-4285-85f6-b7b771761288" />

]

## In production environment how to reboot the server?

Step 1: Application team will stop application.

Step 1.2: Disable configuration of dataguard.

Step 2: We will stop the DB instance, followed by database.

Step 3: Stop ASM.

Step 4: Make whatever changes you want, which was necessary for the reboot.

Step 5: Start ASM, because that is where we keep our spfile, data files, control files, binary files  in our DATA diskgroup.

Step 6: Once ASM starts start DB.

Step 7: Ask application team to start application.

Step 8:  Enable configuration of dataguard.

## How to check the utilization of Disks?

Code: set line 200 pages 200

code: select name, state, type, round(total_mb / 1024, 2) "SIZE_GB", round(free_mb / 1024, 2) "AVAILABLE_GB", round((total_mb-free_mb) / total_mb * 100, 2) as "USED%" from v$asm_diskgroup;

<img width="1760" height="214" alt="image" src="https://github.com/user-attachments/assets/0f3fb97c-c4e5-490c-a03e-cc09e32b7881" />

## How to check how many disks has been alloted in the server?

code: lsblk -mf

<img width="1444" height="306" alt="image" src="https://github.com/user-attachments/assets/7636586d-24c0-40d9-a850-2df075648e82" />

## How to manually add disk?

Step 1: Check all the disk in server and if there are any free disk.

code: lsblk -mf

<img width="1642" height="621" alt="image" src="https://github.com/user-attachments/assets/b4dfe9c0-a23e-4412-91fd-b50f4d253eb8" />

As you can see that this sdi1 disk is not part of oracleasm.

Step 2: Login to grid user and check the rebalance using **"asmcmd lsdg"** command.

code: su - grid

code: asmcmd lsdg

<img width="1661" height="185" alt="image" src="https://github.com/user-attachments/assets/a81490a8-fb60-4afc-ac3e-9720760d920e" />

Since Rebal shows N that means no new disk is being added or removed as of now.

Step 3: Now we add disk sdi1, but first enter SQL as sysasm.

code: sqlplus / as sysasm

code: alter diskgroup DGDATA add disk '/dev/sdi1' REBALANCE POWER 5;

code: !asmcmd lsdg

<img width="1666" height="608" alt="image" src="https://github.com/user-attachments/assets/2ac0c872-b1ce-413e-950a-586191963193" />

Step 4: Now we check if the rebalancing has been initiated or not.

code: select * from v$asm_operation;

<img width="1130" height="451" alt="image" src="https://github.com/user-attachments/assets/3379f3ba-a1c5-4735-9d46-469192b112d3" />

<img width="1590" height="410" alt="image" src="https://github.com/user-attachments/assets/ca8f0aa9-4f2c-4987-9998-3a0d15da55a2" />

## How to check if all the services, are properly working or not, like Disk group, listener, ASM servies, Diskmon, databases?

code: crsctl stat res -t

<img width="839" height="630" alt="image" src="https://github.com/user-attachments/assets/7967ccdd-3ada-4a35-95ab-cb6153b11b76" />


