# Lockdown Profile

## What is a lockdown profile?

Ans: It helps us to restrict the activities in PDB level.  

A lockdown profile is an Oracle security feature (introduced in 12c) that lets you restrict what users are allowed to do inside a PDB, even if they have powerful privileges.

You can block things like:

* ALTER SYSTEM
* CREATE DIRECTORY
* Network access (UTL_HTTP, UTL_FILE)
* External file access
* OS-level integrations

Lockdown profiles can be created in the CDB section only.

## How to create a lockdown profile?

code: create lockdown profile APP_DEV_PROFILE;

<img width="504" height="105" alt="image" src="https://github.com/user-attachments/assets/8edd1223-8d08-4cbf-934e-9a4a3e538c1e" />

## How to check all lockdown profiles created using a view?

code: select profile_name, status from dba_lockdown_profiles;

<img width="584" height="221" alt="image" src="https://github.com/user-attachments/assets/432dc240-0a32-485f-b346-3e41e839da86" />

## How to place restrictions on the lockdown profile that is created?

Code: alter lockdown profile APP_DEV_PROFILE disable statement = ('ALTER SYSTEM') clause all except=('KILL SESSION');

<img width="1149" height="279" alt="image" src="https://github.com/user-attachments/assets/36c60845-9256-46e6-b10e-74bad37da1b3" />

This code means that with the lockdown profile APP_DEV_PROFILE we can disable any user from using the statement 'ALTER SYSTEM' which are generally used for changing the parameter. Except for Kill session. _**It works in PDB layer. It only works for Multitenant Database and not for single instance or stand alone database.**_

## How to apply lockdown profile to a PDB?

Step 1: Switch to PDB:

```
ALTER SESSION SET CONTAINER = TEST01PDB;
```

Step 2: Apply profile:

```
ALTER SYSTEM SET PDB_LOCKDOWN = APP_DEV_PROFILE;
```

## How to stop a pluggable database from CDB?
Step 1: Make sure you are in the CDB i.e. CDB$ROOT.

code: show con_name

<img width="282" height="105" alt="image" src="https://github.com/user-attachments/assets/33c749f3-1fef-4540-8885-4fa7b544e8ec" />

Step 2: Close the PDB.

code: 
```
ALTER PLUGGABLE DATABASE test01pdb CLOSE;
```
<img width="504" height="106" alt="image" src="https://github.com/user-attachments/assets/b0797ce5-2c2d-4ed1-8d28-701b5f0d9882" />

<img width="642" height="144" alt="image" src="https://github.com/user-attachments/assets/80012e6f-5d79-411c-bd2f-ec03910fc918" />



