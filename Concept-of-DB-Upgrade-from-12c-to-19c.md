# Concept of DB Upgrade from 12c to 19c

## Upgradation

There are two types of upgradation:-

1. Hardware Upgradation

2. Software Upgradation

Hardware upgradation includes OS, Storage, Application and DB team.

Software Upgradation:-
 
  Oracle Database Upgradation: 8i--> 9i--> 10g--> 11g--> 12c--> 18c--> 19c--> 21d--> 23ai--> 26ai--> cloud
  g stands for grid, c stands for cloud, i stands for internet

## Why should 12c be upgraded to 19c? / Why is DB upgradation required?

Ans:

* To get new features
* Cloud Services
* Security
* Performance
* Oracle Support
* Cost effective


## What is Oracle support?

[Oracle Support](https://support.oracle.com/?utm_source=chatgpt.com) is Oracle’s official help and maintenance service for Oracle products. It provides technical assistance, patches, updates, troubleshooting documents, and direct support from Oracle engineers.

Organizations using Oracle Database purchase Oracle Support so their databases remain secure, stable, and updated.

Suppose a company has 11g database, and suppose the control file has been deleted somehow, now none of the company teams and engineers (i.e. DBA, Senior DBA, Solution Architect, Technical Engineers) has been able to resolve the issue. Then the company ask support from Oracle to resolve these issue, from Oracle their software engineers and designers will come and resolve the issue. This is why company pays Oracle lakhs and crores of rupees for oracle support. 

But the thing to remember is each version of the Database has a specific date for oracle support. For example, 11g database will not receive Oracle support after 2019, 12c till 2019, 19c till 2030, 23ai till 2033. So if a 11g database crashes after 2019 and the company can't resolve the issue, then oracle support will not be provided. So, it is important we upgrade out Database before Oracle Support's expiry date runs out for that version of the Oracle Database. Even after expiration of Oracle Support of that DB version, oracle will resolve that issue but it will charge more money than the license of the DB itself.

_**So it is better and safer to upgrade Oracle DB before Oracle support for that DB version expires**_.

<img width="1720" height="1028" alt="image" src="https://github.com/user-attachments/assets/ca65c612-f16d-4ece-a7f7-74bdb6a19646" />

## Difference between Upgradation and Migration?

Upgradation:- 