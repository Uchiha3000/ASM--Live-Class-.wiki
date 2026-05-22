## Introduction
In Linux servers, the .bash_profile file is used to define environment variables and settings that are automatically loaded when a user logs in.

For Oracle Database, proper Bash profile configuration ensures:

* Correct Oracle Home usage
* Proper ORACLE_SID setup
* PATH configuration
* Easy database administration

Without correct environment variables, Oracle commands like `sqlplus`, `rman`, or `lsnrctl` will not work properly.

## Finding bash profile location

In home location, we code: `ls -ltrha`

<img width="947" height="345" alt="image" src="https://github.com/user-attachments/assets/3d542424-5b1b-4b5f-a29e-fbeee6a24020" />

As you can see the bash profile is present here.

## Understanding Bash profile

So we check what is inside bash profile.

code:  vi .bash_profile

<img width="1017" height="622" alt="image" src="https://github.com/user-attachments/assets/0401b10c-cf92-4deb-9db5-5ea02397d99b" />

As you can see inside the bash profile we have:- 

**PATH=$PATH:$HOME/.local/bin:$HOME/bin**

**export PATH**

You know from any location or directory ". oraenv" and "sqlplus / as sysdba" both these command work, it is because of this location **PATH=$PATH:$HOME/.local/bin:$HOME/bin** set inside bash profile. Check out oraenv and sqlplus locations.

code: 
```
find /u01 -name oraenv
``` 

code: 
```
find /u01 -name sqlplus
``` 
 
<img width="1154" height="822" alt="image" src="https://github.com/user-attachments/assets/38fe7719-e4f8-45e6-97de-0531fb929c28" />


## Setting Database environments and path inside bash profile

Step 1: Before making changes in bash profile make sure, you take a backup of bash profile.

code: cp .bash_profile bkp_bash_profile

<img width="645" height="57" alt="image" src="https://github.com/user-attachments/assets/7538137e-52af-4a3f-9874-748ebd2499ba" />

Step 2: Setting prod database environment. Open the bash profile and add these part inside bash profile

code: vi .bash_profile

code: 
```
#Oracle Database login banner
echo "**********************************************"
echo "Welcome to Oracle Database prod Environment"
echo "**********************************************"
echo "Hostname : $(hostname)"
echo "Username : $USER"
echo "Environment: UAT"
echo "***********************************************"
echo "Set environment variables for Oracle databases"
echo "                                               "
echo "Database 1. prod         . ~/.prod_profile    "

echo "                                               "
echo "***********************************************"

#SQL*Plus with readline support
alias sql='sqlplus / as sysdba'
```

<img width="1111" height="938" alt="image" src="https://github.com/user-attachments/assets/9722d7e5-d099-4c72-a317-b3c276d49261" />


Here _**alias sql='sqlplus / as sysdba'**_ means that now instead of **sqlplus / as sysdba** we can now only write sql and the system will return the same output.

Step 3: Now we will create a .prod_profile file to input all the main database details.

code: vi .prod_profile

In it we will write this code.

code: 
```
export TMP=/tmp
export TMPDIR=$TMP

# Oracle environment variables
export ORACLE_HOSTNAME=localhost.localdomain
export ORACLE_UNQNAME=prod
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export ORACLE_SID=prod
export ORACLE_TERM=xterm

#PATH settings
export PATH=/usr/sbin:/usr/local/bin:$PATH
export PATH=$ORACLE_HOME/bin:$PATH

#Library paths
export LD_LIBRARY_PATH=$ORACLE_HOME/lib:/lib:/usr/lib
export CLASSPATH=$ORACLE_HOME/jlib:$ORACLE_HOME/rdbms/jlib

```

<img width="657" height="482" alt="image" src="https://github.com/user-attachments/assets/45d4fa04-9ad8-49b8-86aa-d12b57eacd33" />

Step 4: Now we make changes in the kernel level.

code:
```
source .prod_profile
```

code:
```
source .bash_profile
```
<img width="644" height="327" alt="image" src="https://github.com/user-attachments/assets/1c4750fa-ad63-4eaf-93d1-f672aae83145" />

## Add alert log in bash profile

Step 1: Find alert log file location.

code:  find /u01 -name alert*.log

So our alert log location for prod database is:

```
/u01/app/oracle/diag/rdbms/prod/prod/trace/alert_prod.log
```

<img width="1050" height="467" alt="image" src="https://github.com/user-attachments/assets/a43893be-a5a3-4201-9fc9-e9b8f1d9eb06" />

Step 2: Open bash profile and add alert log.

code: `vi .bash_profile`

code:
```
alias alert='tail -100f /u01/app/oracle/diag/rdbms/prod/prod/trace/alert_prod.log'
```

<img width="1438" height="970" alt="image" src="https://github.com/user-attachments/assets/4983215a-1a9a-4905-98ff-e31a874d553a" />

Step 3: Make changes in Kernel level.

code: 
```
source .bash_profile
```

<img width="606" height="267" alt="image" src="https://github.com/user-attachments/assets/21d60085-c237-41f6-9a68-58e2980ea255" />

Step 4: Now lets check if it worked or not.

code: `. ~/.prod_profile`

code: `alert`

<img width="840" height="770" alt="image" src="https://github.com/user-attachments/assets/ea9ef10d-1b34-42f3-aa6d-71b5cd1c8bb1" />
<img width="775" height="928" alt="image" src="https://github.com/user-attachments/assets/34061fc3-4ae2-4e7e-adb7-65a5af705704" />
<img width="953" height="592" alt="image" src="https://github.com/user-attachments/assets/0a456109-6512-4552-991d-e242e27d1bb7" />
 