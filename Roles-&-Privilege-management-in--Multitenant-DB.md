# Roles & Privilege management in  Multitenant DB 

There are two types of privilege:-

**1. _System Privilege_**

**2. _Object Privilege_**

## How to grant a system privilege to a common user?

code: grant create session to c##u2;

<img width="433" height="89" alt="image" src="https://github.com/user-attachments/assets/5b55aa55-13b0-4b9a-baba-6d92a777f619" />

So the privilege is for container database but this privilege won't work in PDB. So we change the code a little and add container=all.

code: grant create session to c##u2 container=all;

<img width="1049" height="238" alt="image" src="https://github.com/user-attachments/assets/b612e246-434f-4f36-b8a7-660e9edd8711" />


## How to check if a system privilege has been granted to a common user using views?

code: select CON_ID, GRANTEE, PRIVILEGE, ADMIN_OPTION, COMMON from cdb_sys_privs where GRANTEE like 'C##U2';

<img width="1023" height="96" alt="image" src="https://github.com/user-attachments/assets/d9c0ba72-374d-40ea-a911-35c567ff4e92" />

[_The next image is after the new code:_ **select CON_ID, GRANTEE, PRIVILEGE, ADMIN_OPTION, COMMON from cdb_sys_privs where GRANTEE like 'C##U2';**]

<img width="1048" height="237" alt="image" src="https://github.com/user-attachments/assets/0512a305-d675-41cf-a93a-c57c72ce56b8" />

As you can see, the grant session privilege is common for both the CDB and the PDB now.

## PART 1: Grant/Revoke in CDB (ROOT)

## 🔹 Grant to COMMON USER (global)

```
GRANT CREATE SESSION TO C##U2 CONTAINER=ALL;
```

✔️ User can login in all PDBs

## 🔹 Revoke from COMMON USER

```
REVOKE CREATE SESSION FROM C##U2 CONTAINER=ALL;
```

## 🔹 Grant only in ROOT (not PDBs)

```
GRANT CREATE SESSION TO C##U2;
```

👉 Same as:

CONTAINER=CURRENT

## PART 2: Grant/Revoke in PDB

👉 Step 1: Switch to PDB

```
ALTER SESSION SET CONTAINER = ORCLPDB1;
```

## 🔹 Grant to LOCAL USER

```
GRANT CREATE SESSION TO U1;
```
✔️ Works only in this PDB

## 🔹 Revoke from LOCAL USER

```
REVOKE CREATE SESSION FROM U1;
```

## 🔹 Grant to COMMON USER (inside PDB)

```
GRANT CREATE SESSION TO C##U2;
```

👉 This gives:

✔️ Access only in THIS PDB

