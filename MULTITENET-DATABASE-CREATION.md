# How to install a pluggable database and a container database.

# Creating a database using multitenant architecture

Step 1: Check if ASM is running or not. Set up the environment.

code: ps -ef|grep pmon

code: .oraenv

code: prod

<img width="752" height="148" alt="image" src="https://github.com/user-attachments/assets/5bb45ea8-a0f1-4d3c-a99f-2f9d870e6841" />

Step 2: Lets start the creation of database using Database creation assistant.

code: . dbca

<img width="559" height="140" alt="image" src="https://github.com/user-attachments/assets/75b9a823-8faf-4686-9d44-cdfc4deae9f1" />

As the dbca opens select the first option and click on next.

<img width="1010" height="805" alt="image" src="https://github.com/user-attachments/assets/481381df-d222-4b22-897c-3e8ce6595e18" />

In creation mode select Advanced Configuration.

<img width="1006" height="797" alt="image" src="https://github.com/user-attachments/assets/b6ebea2c-45fb-4075-abf2-5a32425e819e" />

In deployment type don't change anything and click on Next.

<img width="1007" height="790" alt="image" src="https://github.com/user-attachments/assets/bbbf96f1-5841-4e99-a6d1-120a35b26c42" />

In Database Identification step give the database name i.e. Global database name and give the instance name i.e. SID. We will give it as test01. Here in Create a contianer database option you get to choose the number of PDBs (Plugable Databases) and its name. We are keeping it 1 and naming it as test01pdb.

<img width="1005" height="795" alt="image" src="https://github.com/user-attachments/assets/636aedbb-0e24-4d94-bc31-90e90ca8443a" />

In Storage Option select the database file location as "+DATA/{DB_UNIQUE_NAME}" and click on Next.

<img width="1003" height="790" alt="image" src="https://github.com/user-attachments/assets/743fc984-4017-4aff-b363-98fc5c954c93" />
 
In the Storage option, check the check boxes of Specify Fast Recovery Area and Enable Archiving, and click Next.

<img width="1000" height="796" alt="image" src="https://github.com/user-attachments/assets/ae33d5cf-3c46-4664-837a-dc9b7270d18d" />

In the network configuration, don't change anything and click Next.

<img width="1002" height="791" alt="image" src="https://github.com/user-attachments/assets/35f83dfb-9429-42ff-bea2-14afaf5b1bbe" />

Don't check on anything in the Data Vault Option and click Next.

<img width="997" height="791" alt="image" src="https://github.com/user-attachments/assets/851d028b-209f-435a-89fd-dfe66468d275" />

In Configuration Options you don't have to worry about the SGA size and PGA size in the Memory tab, because the system will set them automtically. In Sample Schemas tab check on the check box for adding sample schema.

**[Note: In production environment we don't add sample schema]**

<img width="1002" height="784" alt="image" src="https://github.com/user-attachments/assets/1d2ad8d8-b1e4-4db1-bad0-03f29d10ab78" />

In management options uncheck the **configuration Enterprise Manager (EM) database express** and click on Next button.

<img width="1006" height="798" alt="image" src="https://github.com/user-attachments/assets/2b9f3b75-5543-4480-9375-1685043f3919" />

In user credentials stage select the option of Use the same administritive password for all accounts and give the password as oracle and click Next.

<img width="1006" height="797" alt="image" src="https://github.com/user-attachments/assets/b836354b-642c-45e6-aab7-c4a28da1ed37" />

Don't change anything in the credentials option and click Next button.

<img width="1003" height="792" alt="image" src="https://github.com/user-attachments/assets/e2048e2c-9eaa-4233-aa9f-7e4ee1c76ba4" />

In summary page click Finish.

<img width="1001" height="790" alt="image" src="https://github.com/user-attachments/assets/67fdb07b-abe3-40c2-abc3-cd6e9b355b0c" />

Click on Finish.

<img width="1005" height="800" alt="image" src="https://github.com/user-attachments/assets/9f4bfe52-ac4a-4e8b-a66c-1026d520a0f7" />

## How to check if a database is normal or multitenant?

Ans: We use the code: show pdbs

This shows pluggable database, as you can see below in prod this command returns nothing, but in test01 it returns something.

<img width="700" height="342" alt="image" src="https://github.com/user-attachments/assets/21fe57b7-8779-4037-a054-d7164c24d14d" />

<img width="805" height="448" alt="image" src="https://github.com/user-attachments/assets/1ae5964d-ee6d-429a-a46a-ba4511f4144e" />

## How to check multiple parameters related to pdb?

code: show parameter pdb

<img width="716" height="601" alt="image" src="https://github.com/user-attachments/assets/aff196ca-7f29-4825-8a19-0fec38175d53" />

_Another way to identify if a database is multitenant or not is by checking the taget_pdbs parameter. A standalone DB will have 0  target_pdbs, while a multitenant DB has 0 target_pdbs._

<img width="740" height="862" alt="image" src="https://github.com/user-attachments/assets/7cfa7a0d-289d-480b-a51d-c4aadbbb9ac2" />

<img width="654" height="483" alt="image" src="https://github.com/user-attachments/assets/53d04128-1864-4e7c-8367-68744ce1fdb8" />

## Understanding CDB (Container Database) and PDB (Pluggable Database)

What are CDB and PDB?
🔹 CDB (Container Database)

 Think of CDB as the main container (big box)

* It holds the Oracle instance + background processes
* It contains multiple databases inside it
🔹 PDB (Pluggable Database)

Think of PDB as small databases inside the container

* Each PDB behaves like a separate database
* Has its own:
  1. Users
  2. Tables
  3. Datafiles

📦 Simple Analogy

 Imagine a hostel 🏨

CDB = Hostel building

PDB = Individual rooms

Each room:

Has different people (users)

Has its own stuff (data)

But:

Same electricity, water, security (shared resources)

🧱 Structure

CDB (Main Container)
│
├── PDB1 (User Database)
├── PDB2 (User Database)
└── PDB3 (User Database)

🔍 Inside a CDB

A CDB has 3 important parts:

1️⃣ CDB$ROOT

👉 Main/root container

Stores Oracle system metadata
Shared across all PDBs
2️⃣ PDB$SEED

👉 Template database

Used to create new PDBs
Read-only
3️⃣ User PDBs

👉 Actual working databases

Example: TEST01PDB


## How to login to CDB and PDB?

### Logging in to TEST01PDB pdb.

Step 1: Check the pdb name.

code: show pdbs

Step 2: Log in to the TEST01PDB via this code.

code: alter session set container=TEST01PDB;

<img width="773" height="391" alt="image" src="https://github.com/user-attachments/assets/4d27708c-b748-4e3e-b45d-132ab652c46c" />

### Logging in to CDB.

When we set the environment and enter SQL via **"sqlplus / as sysdba"** that is our CDB. Here is how I can prove it. 

Step 1: Enter SQL and show pdbs.

<img width="765" height="401" alt="image" src="https://github.com/user-attachments/assets/0f258448-0c75-47d2-addb-6166386ddb94" />

As you can see we have con_id 2 and 3, which are PDB$SEED and TEST01PDB in con_name. TEST01PDB is a pluggable database and PDB$SEED is a template of sorts. 

So where is con_id 1 and what is it's con_name. 

<img width="760" height="582" alt="image" src="https://github.com/user-attachments/assets/62acf03f-6c06-4047-bab9-8d877bc88770" />

So this CDB$ROOT is the container Database and in it we can create 254 pluggable database. So we are already inside CDB.

OR, use

code: **alter session set container=CDB$ROOT;**

<img width="439" height="79" alt="image" src="https://github.com/user-attachments/assets/42a151da-68f3-4975-b4f6-4f8e586786c8" />


## What is PDB$SEED?

Ans: It is a template database that is used to create new PDBs.

## How to start a PDB database?

Step 1: Login to pdb.

Step 2: Start the pdb database.

code: alter database open;

<img width="866" height="518" alt="image" src="https://github.com/user-attachments/assets/b4a38e5f-1471-42a7-a2b4-d32563879ee0" />

## How to check all log files location using view?

code: select * from v$diag_info;

<img width="766" height="896" alt="image" src="https://github.com/user-attachments/assets/af76df4c-c02b-47f0-a3c3-2f13bcd94945" />

## What type of users are there in a multitenant database?

Ans: There are two types of users in a multitenant database:-

1. Common User- It is created in the CDB. It can be used in both CDB and PDB.

2. Local User

## How to create a common user?

Ans: The common user has a prefix of **"c##"**.

code: create user c##u2 identified by oracle account unlock;

<img width="948" height="852" alt="image" src="https://github.com/user-attachments/assets/8edc3867-4bcd-4ffc-9491-4fb65aec7473" />

As you can see even when we enter into pdb we can still see the common user. First, we logged in to the PDB database and started it and checked if we have the newly created common user.

<img width="907" height="831" alt="image" src="https://github.com/user-attachments/assets/b22bd427-8ce2-432b-9230-21685184263d" />

## How to create a local user?

Step 1: Login into the pdb.

code: alter session set container=TEST01PDB;

code: alter database open;

Step 2: Create a normal user now.

code: create user u1 identified by oracle account unlock;

<img width="685" height="345" alt="image" src="https://github.com/user-attachments/assets/979be873-426e-48f9-a8dd-cb3fc45501fb" />

Step 3: Check if the u1 user is created or not.

code: set line 200 pages 200

code: select username from dba_users;
 
<img width="634" height="903" alt="image" src="https://github.com/user-attachments/assets/44b0a1bd-adb4-4bae-9550-460f1359d0f1" />

## Why are we seeeing both C##U2 common user and U1 local user both in pluggable database?
 
<img width="631" height="903" alt="image" src="https://github.com/user-attachments/assets/7472e6e3-8961-4aeb-ae26-79f46d3a3b9c" />

Ans: We are seeing C##U2 user in pdb because it is a user of container database i.e. a common user, but it can only be created in a container database, not in a pluggable database. 

## What is the view for common user?

code: desc cdb_users

code: select username from cdb_users;

<img width="1450" height="548" alt="image" src="https://github.com/user-attachments/assets/ea915d7f-5c42-4716-93b6-3707f6665c8d" />

<img width="1036" height="867" alt="image" src="https://github.com/user-attachments/assets/d06521c3-e76d-4338-9e4b-35c0a0b41cdf" />

## How to find our con_id of C##U2 user using cdb_users view?

code: select con_id, username, common, oracle_maintained from cdb_users where username='C##U2';
 
<img width="1469" height="286" alt="image" src="https://github.com/user-attachments/assets/4f0dc4eb-8a84-40f5-90de-9fe15ea45504" />

## How to create common user that is replicated in all of the PDB's?

code: create user c##u3 identified by oracle account unlock CONTAINER=ALL;

<img width="685" height="112" alt="image" src="https://github.com/user-attachments/assets/1021ab94-71b4-410e-8206-83d67447028e" />

**"CONTAINER=ALL"** _means that c##u3 which is a common user will have access to all the pdb within this particular cdb._