# PARAMETER & PASSWORDFILE:

## 1. Create pfile from spfile to location '/home/oracle/init<sid.ora>'
code: create pfile= '/home/oracle/initprod.ora' from spfile;

<img width="544" height="127" alt="image" src="https://github.com/user-attachments/assets/2e35efd3-0162-42dc-ab1d-4bedc8019abf" />

<img width="688" height="537" alt="image" src="https://github.com/user-attachments/assets/38ff7be9-00cd-4487-843c-f995057acae4" />

## 2. Create password file with sys password as oracle1
code: orapwd file=$ORACLE_HOME/dbs/orapwprod password=oracle1 entries=5 force=y;



## 3. Create parameter file in different location /u01 & start the DB to up and running condition.
code: create pfile='/u01/initprod.ora' from spfile;

code: shu immediate

code: startup pfile='/u01/initprod.ora'

<img width="602" height="362" alt="image" src="https://github.com/user-attachments/assets/e7d71456-5ae7-427d-b07d-783ab3e68610" />


## 4. How to check all parameters associated with database?

code: show parameter

<img width="671" height="276" alt="image" src="https://github.com/user-attachments/assets/2e8f9620-f943-419a-b0b7-c1cdf63ca936" />


## 5. How to change specific parameters with Scope=both/spfile/memory?

code: alter system set processes= 400 scope=both;

code: alter system set processes= 400 scope=spfile;

code: alter system set processes= 400 scope=memory;

<img width="617" height="78" alt="image" src="https://github.com/user-attachments/assets/188ab315-8cb9-42ef-8783-c003e0a58dc0" />

## 6. How to check which parameter files required DB bounce for the changes to get reflected?

code: select name, value, issys_modifiable from v$parameter where issys_modifiable='FALSE';

<img width="864" height="458" alt="image" src="https://github.com/user-attachments/assets/26ad888c-21e7-40e7-8052-db0c98bda93c" />

## 7. How to check which parameter files which can be change dynamically ?

code: select name, value, issys_modifiable from v$parameter where issys_modifiable='IMMEDIATE';

<img width="857" height="560" alt="image" src="https://github.com/user-attachments/assets/8c8a5937-7e64-4415-b1b5-5524ca4b0b82" />

## 8. How to check which parameter files cannot be changed?

code: select name, value, issys_modifiable from v$parameter where issys_modifiable='FALSE';

<img width="833" height="450" alt="image" src="https://github.com/user-attachments/assets/c05e3a26-2b59-48d7-ae3f-eb4089ca1440" />

# PROCESS & SESSION:

## 1. How to check total/active/inactive session?

For Total Sessions:-

code: select count(*) as total_session from v$session;

For Inactive Sessions:-

code: select count(*) as inactive_session from v$session where status='INACTIVE';

For Active Sessions:-

code: select count(*) as active_session from v$session where status='ACTIVE';

<img width="761" height="381" alt="image" src="https://github.com/user-attachments/assets/067e1c76-009c-4f05-95de-56851df10654" />
 
## 2. How to identify and kill inactive session?

code: select sid, serial#, username, status, program from v$session  where status='INACTIVE' and username is not null;

## 3. How to kill multiple inactive session via script?

## 4. Commands to check blocking session?

## 5. How to increase process parameters?