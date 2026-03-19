# PARAMETER & PASSWORDFILE:

## 1. Create pfile from spfile to location '/home/oracle/init<sid.ora>'
code: create pfile= '/home/oracle/initprod.ora' from spfile;

## 2. Create password file with sys password as oracle1
code: orapwd file=$ORACLE_HOME/dbs/orapwprod password=oracle1 entries=5 force=y;

## 3. Create parameterfile in different location /u01 & start the DB to up and running condition.
code: create pfile='/u01/initprod.ora' from spfile;

code: shu immediate

code: startup pfile='/u01/initprod.ora'

## 4. How to check all parameters associated with database?

code: show parameter;

## 5. How to change specific parameters with Scope=both/spfile/memory?

code: alter system set processes= 400 scope=both;

code: alter system set processes= 400 scope=spfile;

code: alter system set processes= 400 scope=memory;

## 6. How to check which parameter files required DB bounce for the changes to get reflected?

code: select name, value, issys_modifiable from v$parameter where issys_modifiable='FALSE';

## 7. How to check which parameter files which can be change dynamically ?

code: select name, value, issys_modifiable from v$parameter where issys_modifiable='IMMEDIATE';

## 8. How to check which parameter files cannot be changed?

code: select name, value, issys_modifiable from v$parameter where issys_modifiable='FALSE';