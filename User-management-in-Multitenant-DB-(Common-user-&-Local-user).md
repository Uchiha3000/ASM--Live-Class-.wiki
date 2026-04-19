# User management in Multitenant DB (Common user & Local user)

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