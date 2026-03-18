# PARAMETER & PASSWORDFILE:

## * Create pfile from spfile to location '/home/oracle/init<sid.ora>'
code: create pfile= '/home/oracle/initprod.ora' from spfile;

## * Create password file with sys password as oracle1
code: orapwd file=$ORACLE_HOME/dbs/orapwprod password=oracle1 entries=5 force=y;

## * Create parameterfile in different location /u01 & start the DB to up and running condition.
code:

## * How to check all parameters associated with database?
## * How to change specific parameters with Scope=both/spfile/memory?
## * How to check which parameter files required DB bounce for the changes to get reflected?
## * How to check which parameter files which can be change dynamically ?
## * How to check which parameter files cannot be changed?