# Concept of Patching ,Opatch, OPatch, lsinventory,version

## What is a Bug?

A bug is an error, flaw, or unintended behavior in software.

* It causes incorrect results or unexpected behavior
* Can affect performance, security, or functionality

👉 Example:
A query returns wrong data, or the database crashes under load — that’s a bug.

## What is a Patch?

A patch is a piece of software provided by the vendor (like Oracle) to fix bugs or improve the system.

* Fixes known issues
* May include security updates
* Can also improve performance or features

👉 Example:
Oracle releases a Release Update (RU) to fix multiple bugs and vulnerabilities.

## What is Patching?

Patching is the process of applying a patch to the software.

* Done using tools like OPatch in Oracle
* Updates the system without reinstalling everything
* Ensures the system is secure and stable

👉 Example workflow:

Download patch
Apply using OPatch
Verify installation

_**Patching is the process of applying updates (called patches) to software in order to fix bugs, close security vulnerabilities, and improve performance or stability. Instead of reinstalling the entire system, patching updates only the necessary components, ensuring the software remains secure, reliable, and up to date.**_


## How does Samsung handle patching?

**Ans:** Samsung company identifies a number of issues/problem which we are gonna call bugs. These bugs can be like, slowness of the phone, or app, screen issue, hung of apps, battery issue, old functionality, security, heating issue. After Samsung R&D team identifies the bug they create code which are gonna solve these problems. These patches of code is called patch. Now they release this patches over the network and we as user receive these patches. So when we install these patches to fix our bugs that is called patching.

<img width="1919" height="1078" alt="image" src="https://github.com/user-attachments/assets/08b056b5-7a1c-4034-9984-ce46edce04b5" />

## What is opatch and why is it necessary?

**Ans:** _OPatch is a utility tool provided by Oracle used to apply, rollback, and manage patches in Oracle software and Database._

_It is necessary because it ensures patches are installed correctly, helps resolve bugs and security issues, and maintains the integrity and consistency of the Oracle environment without requiring a full reinstallation._

For example, if we want to use Ms word, Excel, ppt we can't use it without MS office. Similarly, we can't apply patch without the help of Opatch.


## What is oracle patching?

**Ans:** The process of applying a patch to an Oracle software or DB via the utility tool named as Opatch is called patching.

## What is bundle patch?

**Ans:** A **bundle patch** is a collection of multiple fixes packaged together and released as a single patch by Oracle Corporation.

Instead of applying many individual patches, you apply one bundle patch that includes:

* Bug fixes
* Security updates
* Minor improvements

In short, it simplifies patching by combining several updates into one tested package, making maintenance easier and more reliable.

Oracle releases patch quaterly. Like January, April, July and October.

<img width="1658" height="766" alt="image" src="https://github.com/user-attachments/assets/24483f18-cdf1-4a67-93f2-7a11ee42dce4" />

## What was the last patch that was applied to the DB?

<img width="777" height="266" alt="image" src="https://github.com/user-attachments/assets/55108573-bddd-4d4d-abb4-3e2c3aa890d1" />

Ans: It's 19.3.0.0 you can see it from here.

## How to check your opatch version?

Step 1: Go to dbhome_1 location and find the OPatch directory.

code: cd /u01/app/oracle/product/19.0.0/dbhome_1/

code: ls -ltrh|grep OPatch

Step 2: Go to the OPatch directory and check all it's content.

code: cd OPatch

code: ls -ltrh

Step 3: Now in the OPatch directory, you can find opatch file.

Step 4: Now using this file we will find opatch version.

code: ./opatch version

Our opatch version is 12.2.0.1.17

<img width="742" height="656" alt="image" src="https://github.com/user-attachments/assets/568f003c-b161-425c-815c-0e83be5f00ab" />

## What does the command "./opatch lsinventory" do?

Ans: This command is used to display the patch inventory of the Oracle Home. 

It shows details such as:-

* Installed patch IDs

* Patch descriptions

* Oracle software version

* Components installed

In short: it helps you verify which patches are applied and check the current patch level of your Oracle environment.

<img width="1288" height="462" alt="image" src="https://github.com/user-attachments/assets/100fdf62-0bc7-49e6-9369-10421373a604" />

<img width="860" height="520" alt="image" src="https://github.com/user-attachments/assets/d602104a-e90f-4014-9cc9-34e0b63f4abd" />

<img width="899" height="898" alt="image" src="https://github.com/user-attachments/assets/55ed9538-9e36-485a-8e87-8ec7df7248c4" />

<img width="857" height="758" alt="image" src="https://github.com/user-attachments/assets/6747c94f-207d-4678-9819-3f40b08e36a2" />

## Patch date and Bug number

All these numbers that you see are the bugs (these bugs are found in multiple companies and are reported) that are fixed in this patch.
 
<img width="823" height="482" alt="image" src="https://github.com/user-attachments/assets/4031119a-b5f2-4d42-a131-35b28086db4c" />

Now to identify when this path was released.

<img width="786" height="660" alt="image" src="https://github.com/user-attachments/assets/95a659df-acc8-4949-ae60-d17d109a7441" />

The number that you see **"190416"** this is in yy-mm-dd format. So we can see that patch was released in 16th April 2019.

## Unzipping patch

Step 1:Unzip the patch in u01 directory.

code: unzip -q -o p33859214_190000_Linux-x86-64.zip -d /u01

<img width="966" height="342" alt="image" src="https://github.com/user-attachments/assets/92aa3987-9438-4ca6-a452-e3464022df32" />

## Upgrading Opatch

Step 1: Find the previous Opatch directory.

code:  cd /u01/app/oracle/product/19.0.0/dbhome_1/

code: ls -ltrh|grep Opat

<img width="703" height="108" alt="image" src="https://github.com/user-attachments/assets/a9f4f015-144a-4c48-b24c-44708083be0d" />

Step 2: Take backup of the old Opatch directory.

code: mv OPatch bkp_OPatch

<img width="561" height="24" alt="image" src="https://github.com/user-attachments/assets/c3f8bc30-392d-4527-bc09-646a3aa76678" />

<img width="623" height="75" alt="image" src="https://github.com/user-attachments/assets/fcd4ec92-c89a-4ae3-bfce-6e262f17439e" />

Step 3: Now we unzip the new opatch version from root user.

<img width="1219" height="53" alt="image" src="https://github.com/user-attachments/assets/30379048-a725-4d0e-ab7c-143088c414b9" />

Step 4: Now, we check if the new OPatch directory has been created in the dbhome_1 location.

<img width="702" height="119" alt="image" src="https://github.com/user-attachments/assets/14cf043d-497a-4b5a-9ec3-9ab12cbec19d" />

See we have the new OPatch and backup of the previous OPatch. 

Step 5: Now as you can see that the new OPatch directory has root for both it's owner and group name.

<img width="641" height="117" alt="image" src="https://github.com/user-attachments/assets/c51b9db3-23ca-4ee0-af74-e9fdc42ac1dc" />

We need to change it to oraacle as owner and oinstall as group name. So go to root user.

code:  cd /u01/app/oracle/product/19.0.0/dbhome_1/

code: chown -R oracle:oinstall OPatch

<img width="687" height="221" alt="image" src="https://github.com/user-attachments/assets/3f90dd26-c7c2-4ce0-9ad1-3602f8d26961" />

Step 6: Now we check the new opatch version.

Go inside the new OPatch directoy and search if opatch file exists or not.

code: cd OPatch/

code: ls -ltrh

code: ./opatch version

<img width="745" height="711" alt="image" src="https://github.com/user-attachments/assets/e1fb7520-fc60-478d-b977-f1dd68b5ecf8" />

AS you can see, the new OPatch version is 12.2.0.1.30 

**(12.2.0.1.17---->12.2.0.1.30)**

<img width="742" height="656" alt="image" src="https://github.com/user-attachments/assets/49d3d5fe-41e7-4ee2-b920-63c28e5898cf" />
<img width="745" height="711" alt="image" src="https://github.com/user-attachments/assets/e1fb7520-fc60-478d-b977-f1dd68b5ecf8" />

## README.html file inside the patch

Inside the patch 33859214 there is a readme.html file, it contains installation and uninstallation of combo patch instructions, etc. 

<img width="867" height="428" alt="image" src="https://github.com/user-attachments/assets/6b3905f8-9c1f-4da9-9c03-6dfc50c8aa2c" />

Infact all the patch inside the 33859214 contains a README.html file. Please read the file before proceeding furthur and completing it.

## Pre-requisetes 

We have to do these pre-requisites "$ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir <UNZIPPED_PATCH_LOCATION>/33803476/33806152" and "$ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir <UNZIPPED_PATCH_LOCATION>/33803476/33815596"

For the unzipped patch location we will give this "/u01/33859214" because in /u01 we unzipped the patch file and the patch file name is 33859214.

So the codes we will use are these:-
```
$ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u01/33859214/33803476/33806152
```

```
$ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u01/33859214/33803476/33815596
```

<img width="1479" height="391" alt="image" src="https://github.com/user-attachments/assets/51de9caf-db85-49a7-bfe1-20c55080126f" />

<img width="1368" height="398" alt="image" src="https://github.com/user-attachments/assets/ad40edbc-8755-4acb-bf2c-d969635c12ad" />

## Checking for enough space in ORACLE_HOME

We need minimum 10 Gb in Oracle home location, becuase if we don't then patch will fail.

<img width="1468" height="802" alt="image" src="https://github.com/user-attachments/assets/5d4d2525-477d-4cea-9e2e-5b8c15d801b9" />

Step 1: Create a file in **"/tmp/patch_list_dbhome.txt"** and open it.

code: vi /tmp/patch_list_dbhome.txt

Step 2: Inside the file paste this content.

<UNZIPPED_PATCH_LOCATION>/33803476/33806152

<UNZIPPED_PATCH_LOCATION>/33803476/33815596

code:
```
/u01/33859214/33803476/33806152
/u01/33859214/33803476/33815596
```

<img width="556" height="28" alt="image" src="https://github.com/user-attachments/assets/e2ab229b-0c2b-4c7a-a428-66074b1abf0a" />

<img width="1624" height="991" alt="image" src="https://github.com/user-attachments/assets/56a4d135-b9e4-40c5-9a23-06debbc2b40c" />

Step 3: Now run this code to check free space **"$ORACLE_HOME/OPatch/opatch prereq CheckSystemSpace -phBaseFile /tmp/patch_list_dbhome.txt"** 

code: 
```
$ORACLE_HOME/OPatch/opatch prereq CheckSystemSpace -phBaseFile /tmp/patch_list_dbhome.txt
```

### Failure in sufficient free space:-

<img width="1357" height="466" alt="image" src="https://github.com/user-attachments/assets/ef1fe548-1f0f-466c-9d46-c1806b92630f" />

If we don't have enough free space in / mount point then we get a failure. There are two ways to resolve this free space issue.

1. ### _Free space in the archive log_

Step 1: Set the environment for the database.

code: oraenv

code: prod

Step 2: Open RMAN

code: rman target /

Step 3: Inside RMAN delete archive log

code: delete archivelog all;

<img width="764" height="98" alt="image" src="https://github.com/user-attachments/assets/9a05f038-c3e7-490f-9e5c-31ab4de2da74" />


<img width="868" height="227" alt="image" src="https://github.com/user-attachments/assets/8659b54c-70d5-4bb7-a6c6-8ae4491fe640" />

2. ### _Add a new 20 Gb disk_  

Given below are the pictures of the steps you can take to add new disk of 20 gb.

<img width="977" height="652" alt="image" src="https://github.com/user-attachments/assets/fc9078ca-d0af-454b-b6bf-2922f9985fcc" />
<img width="962" height="897" alt="image" src="https://github.com/user-attachments/assets/c20b320c-9060-46a4-b177-c14cbc9566db" />
<img width="741" height="455" alt="image" src="https://github.com/user-attachments/assets/2269d18d-30cc-4dd9-8e31-57ba3ad47faf" />

**Click on Choose.**

<img width="969" height="894" alt="image" src="https://github.com/user-attachments/assets/e3f49fbe-4abc-4000-a5a0-84ca0d9933a7" />
<img width="648" height="432" alt="image" src="https://github.com/user-attachments/assets/d72eb6f2-fb95-46c1-b3e9-3fa602f6f710" />

**Now input and run these following code in your oracle user to add the new disk in your / mount point:-**


code: 
```
df -h /
```

code:
```
vgs
```

code:
```
vgdisplay
```

code:
```
pvcreate /dev/sdc
```

code:
```
pvs
```

code:
```
vgextend ol /dev/sdc
```

code:
```
vgs
```

code: For checking the / mount point
```
df -h
```

code:
```
lvextend -L+20G /dev/mapper/ol-root
```

code:
```
xfs_growfs /
```

code:
```
df -h /
```
After this run this code again.

code: 
```
$ORACLE_HOME/OPatch/opatch prereq CheckSystemSpace -phBaseFile /tmp/patch_list_dbhome.txt
```

### Applying the patch

Step 1: Stop your DB and listener.

[Note: This step only applies in a stand alone system. If it was real life working cluster then we would need to apply patch one by one we didn't need to stop the DB. Although we would need to stop the listener one by one.]

* _**Find out which database we have to stop (Use root user)**_

   code: . oraenv

   code: +ASM

   code: crsctl stat res -t

<img width="1063" height="773" alt="image" src="https://github.com/user-attachments/assets/7bd30cd3-f557-428c-bc20-00acf8b34d1e" />

* **_Stop the DB using SRVCTL_**

   code: srvctl config database

[srvctl is a command line utility which will help is start and stopping the DB if it is configure with ASM]

   code: srvctl config database -d prod [It is a code that helps shows information and detail of a database]

   code: srvctl stop database -d prod

   code: srvctl stop database -d test01

<img width="773" height="610" alt="image" src="https://github.com/user-attachments/assets/41adc618-9872-4258-b919-eac76b67e174" />

Step 2: Check if the DB and listener are stopped 

code: ps -ef|grep pmon

code: ps -ef|grep tns

<img width="1286" height="182" alt="image" src="https://github.com/user-attachments/assets/d75700be-2a62-4767-b928-b8bbc9757a1b" />

As you can see that grid listener is running so we can ignore that for now, but to stop it login to grid user and stop listener.

code: su - grid 

code: . oranev

code: +ASM

code: lsnrctl stop

<img width="958" height="410" alt="image" src="https://github.com/user-attachments/assets/e6c3729a-a0dd-43f8-bd13-68d5d6866fdb" />

Even here you can ceck and it is down.

<img width="977" height="96" alt="image" src="https://github.com/user-attachments/assets/629cbad7-d33b-41ce-b196-94228f90f861" />

Step 3: Applying patch.

code:
```
/u01/app/oracle/product/19.0.0/dbhome_1/OPatch/opatch apply /u01/33859214/33803476/33806152
```

<img width="1237" height="470" alt="image" src="https://github.com/user-attachments/assets/63c23eba-8804-4d1b-8f06-610952d2f035" />

<img width="1623" height="228" alt="image" src="https://github.com/user-attachments/assets/2d7cdbaf-b3c8-40af-bb99-b0934970ac8b" />

<img width="780" height="804" alt="image" src="https://github.com/user-attachments/assets/ab0a885a-ac13-4298-8bc0-af62d114d6f4" />

<img width="1015" height="839" alt="image" src="https://github.com/user-attachments/assets/a5f7e63b-299a-4624-accd-2f41786b4545" />

<img width="913" height="917" alt="image" src="https://github.com/user-attachments/assets/d97ff590-8846-409c-8876-a9950bfe59e5" />

<img width="1284" height="639" alt="image" src="https://github.com/user-attachments/assets/b2ec40f7-3f05-4b4b-a32e-3482f0f82c09" />




## Patching Process- Prepatching, Patching and Postpatching Activities

19.30RU.

Ticket & Park in queue (Server22 is server where you have to apply 19.30RU Patch// 22nd Feb 2026//Downtime 20PM IST 23PM IST )

PrePatch Activity

1. Download patch 19.30RU / Check readme.html file & Download opatch utility, then place in server.
2. Chcek backup (Succes)
3. Purge recycle bin
4. Chcek invalid objects.
5. Upgrade Opatch utility.
6. Check system space/u01/
[oracle@localhost u01]$ $ORACLE HOME/OPatch/opatch prereq CheckSystemSpace -phBaseFile /tmp/patch_list_dbhome.txt
7. Prerequisite.

[oracle@localhost u01]$ $ORACLE HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u01/33859214/33803476/33806152

[oracle@localhost u01]$ $ORACLE HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u01/33859214/33803476/33815596

Invoking prereq "checkconflictagainstohwithdetail" Prereq "checkConflictAgainstOHWithDetail" passed.

OPatch succeeded.

Patching @20PM.

1. Ask app team to stop application.
2. You will stop DB & Listener.
3. Opatch apply.

Postpatching

1. Validate patch applied or not.
2. Start DB & Listener
3. Ask application team to start application.
4. Utlrp.sql
5. Datapatch verbose.

## How to check if a patch has been applied in the DB from SQL and OS?

For Os:-

code: ./opatch lsinventory

**OR**

code: /u01/app/oracle/product/19.0.0/dbhome_1/OPatch/opatch lsinv|grep desc

<img width="1375" height="685" alt="image" src="https://github.com/user-attachments/assets/d8866eef-dc38-4ea0-ac6c-42f82d8a4d37" />

<img width="942" height="83" alt="image" src="https://github.com/user-attachments/assets/fb314686-a940-411d-ac66-96b62b9f78cc" />

For SQL:-

After the patching is done we set the environment and start the sql 

code: . oranev

code: prod

code: sqlplus / as sysdba

<img width="1033" height="332" alt="image" src="https://github.com/user-attachments/assets/90a1a59d-47f1-4c89-8c5e-56b540a0b8dd" />




## Postpatching

### Starting the database 

code: . oraenv

code: +ASM

code: srvctl start database -d prod

code: srvctl start database -d test01

<img width="825" height="203" alt="image" src="https://github.com/user-attachments/assets/b481acee-ee93-4de2-b841-808cf7bea6d5" />

### How to check the recent updated patch ?

code:  SELECT patch_id, patch_type, action, status, action_time, source_version, target_version, description FROM dba_registry_sqlpatch ORDER BY action_time;

<img width="1615" height="125" alt="image" src="https://github.com/user-attachments/assets/fd3d48e2-ff1d-491c-9001-428fbeb87872" />

As you can see that the datapatch has not been updated. To update it do the following:-

### Run datapatch verbose to update the data patch

code:  cd /u01/app/oracle/product/19.0.0/dbhome_1/OPatch/

code: ./datapatch -verbose

<img width="774" height="30" alt="image" src="https://github.com/user-attachments/assets/517d4ed0-ff33-4fb2-893c-672014ddb872" />

<img width="1383" height="768" alt="image" src="https://github.com/user-attachments/assets/affdbebc-d5fe-4e7b-baca-42d1126bb569" />


### Running utlrp

Check for utlrp in admin directory.

code: cd /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin

code:  ls -ltrh utlrp.sql

<img width="788" height="78" alt="image" src="https://github.com/user-attachments/assets/bccfe57b-7ef8-47cc-aa4e-cb55d45362f8" />

Login to SQL prompt and run the utlrp sql file.

code: . oraenv

code: prod

code: sqlplus / as sysdba

code: @utlrp.sql

<img width="875" height="382" alt="image" src="https://github.com/user-attachments/assets/221df0b5-70f7-480f-9b26-24defd9e081b" />

<img width="1083" height="915" alt="image" src="https://github.com/user-attachments/assets/7c9491b4-f170-47f9-a78a-eaa7f685a8a7" />

<img width="1013" height="937" alt="image" src="https://github.com/user-attachments/assets/f64bc219-5d63-437b-9d5a-d217e4e37fcd" />

code
# ERROR:

<img width="1162" height="43" alt="image" src="https://github.com/user-attachments/assets/e980e2ab-6bd0-429a-9c2d-d33260682598" />

The error we got here is due to $ORACLE_HOME not being set in bash, but don't worry. We have a solution. we set ORACLE_HOME manually.

code: export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1  

code: export PATH=$ORACLE_HOME/bin:$ORACLE_HOME/OPatch:$PATH

code: echo $ORACLE_HOME

code: ls $ORACLE_HOME/OPatch

<img width="1248" height="198" alt="image" src="https://github.com/user-attachments/assets/29a38c17-76a1-4759-9213-4c899ce6f271" />

See now it's working.

<img width="1181" height="223" alt="image" src="https://github.com/user-attachments/assets/2d2bc93f-0fac-4171-beac-2758dffc205b" />
