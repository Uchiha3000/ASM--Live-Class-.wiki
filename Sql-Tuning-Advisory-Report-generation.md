# Sql Tuning Advisory Report generation

## Where is SQL tuning Advisory Report location present?

**Ans:** It is in the same location of AWR, ADDM, ASH reports.

**code:** `cd $ORACLE_HOME/rdbms/admin/`

## How to generate SQL Tuning Advisory Report?

Step 1: Go to the file location and search for sql file called **_sqltrpt.sql_**.

**code:** `cd $ORACLE_HOME/rdbms/admin/`

<img width="469" height="37" alt="image" src="https://github.com/user-attachments/assets/ab478125-a6e7-4854-b90b-b2de75bf0b47" />

**code:** `ll sqltrpt.sql`

<img width="641" height="89" alt="image" src="https://github.com/user-attachments/assets/60fc0792-07a1-49f8-9cf5-a3a031d573d3" />

Step 2: Next enter SQL prompt and run this command.

code:
```
@sqltrpt.sql
```

Step 3: As we run the above command it will show us 15 Most expensive SQL in the cursor cache and 15 Most expensive SQL in the workload repository.

<img width="954" height="858" alt="image" src="https://github.com/user-attachments/assets/5f52e64c-666f-4e01-8f9b-4e65613bc10f" />

15 Most expensive SQL in the cursor cache- It means 15 queries that took longer to execute than most queries in cursor cache which is in Library cache.

15 Most expensive SQL in the workload repository- It means 15 most expensive queroes according to our AWR report.

Step 4: Now it will ask for SQL id.

<img width="592" height="212" alt="image" src="https://github.com/user-attachments/assets/d329f74f-20c7-4409-906b-44d1a26295eb" />

So give the SQL id of the command for which you want to bring out Sql Tuning Advisory Report. I want to bring out the report on this query.

<img width="788" height="297" alt="image" src="https://github.com/user-attachments/assets/e9c1094c-d7e5-40d0-88ec-1d15eebe5e0a" />

So I enter its SQL id.

<img width="841" height="607" alt="image" src="https://github.com/user-attachments/assets/aa5abccc-fb59-4840-ad48-e70e20c8c5bb" />
 
Here is our report, it is showing no recommendation to improve the report.

## What is cursor cache?

**Ans:** Cursor Cache is an area in the Shared Pool of the SGA where Oracle stores information about SQL statements that have already been parsed, including their execution plans.

## How to get the SQL ids of queries?

**Ans:** We will get it from v$sql.

Step 1: Run some SQL statements.

<img width="660" height="418" alt="image" src="https://github.com/user-attachments/assets/f46841dc-f660-4c63-a314-0b37e7ffe067" />

Step 2: Now run this SQL Statement.

code:
```
select sql_id, sql_text from v$sql where sql_text like 'select * from%';
```
<img width="778" height="610" alt="image" src="https://github.com/user-attachments/assets/90ea9fe2-0af4-4a8e-a20f-86225a728963" />

See now we get the SQL id.

## How to generate a SQL Tuning Advisory Report of a particular query or How to create a SQL Tuning Advisory Report manually?

**Ans:** 

Step 1: Create a user give it permission.

code:
```
create user whale identified by oracle;
```

code:
```
grant connect, resource, dba to whale;
```

<img width="517" height="211" alt="image" src="https://github.com/user-attachments/assets/ea55c2f0-6a1e-4bb6-b753-d267c8c1b7e2" />

Step 2: Enter the user and create a tabe named sha_table.

code:
```
conn whale/oracle
```

<img width="287" height="74" alt="image" src="https://github.com/user-attachments/assets/e9a92111-41e0-40e4-bcff-4fd4e5a770ab" />

code:
```
create table sha_table (id number(10), name varchar2(26));
```

<img width="719" height="80" alt="image" src="https://github.com/user-attachments/assets/9d52b9ea-2dcb-4f77-8d09-f56f03b96e69" />

code:
```
insert into sha_table values(&id, '&name');
```

<img width="693" height="713" alt="image" src="https://github.com/user-attachments/assets/73068b79-2020-49fd-aa41-59d5a469c87e" />

Now we insert number and name as we wish.

<img width="674" height="919" alt="image" src="https://github.com/user-attachments/assets/ef4f8349-d202-4ea2-90b4-21dc94db98a7" />

Now commit.

<img width="228" height="151" alt="image" src="https://github.com/user-attachments/assets/60f51043-bdfd-4b1f-b7d6-24f4d89cc4a3" />

Step 3: Now we will perform 2 select query operations.

code:
```
select * from sha_table;
```

code:
```
select * from sha_table where id=1;
```

<img width="657" height="628" alt="image" src="https://github.com/user-attachments/assets/d17381e8-e456-4173-899f-5e810e3adb26" />

Step 4: Now lets find these select statements  SQL id.

code:
```
select sql_id, sql_text from v$sql where sql_text='select * from sha_table%';
```

<img width="991" height="214" alt="image" src="https://github.com/user-attachments/assets/a3a53763-c64f-4e88-8231-879b09912a15" />

Step 5: Now the real manual creation of tuning task comes in play.

code:
```
declare
task_nm varchar2(100);
begin 
task_nm := dbms_sqltune.create_tuning_task(SQL_ID=> 'fg0r96xyms1dc', TASK_NAME => 'SQL_TUNING_TASK_fg0r96xyms1dc');
end;
``` 

<img width="1496" height="324" alt="image" src="https://github.com/user-attachments/assets/d3ed258d-8ddf-4c1d-ac11-6060a081dc47" />

Step 6: Now lets check the status of the SQL tuning task.

code:
```
select task_name, status from dba_advisor_log where task_name = 'SQL_TUNING_TASK_fg0r96xyms1dc';
```

<img width="1557" height="231" alt="image" src="https://github.com/user-attachments/assets/6219db13-235c-4c36-964b-b334eb87f499" />

Step 7: Now we will execute the task since its status is initialised.

code:
```
exec dbms_sqltune.execute_tuning_task (TASK_NAME => 'SQL_TUNING_TASK_fg0r96xyms1dc');
```

<img width="1533" height="317" alt="image" src="https://github.com/user-attachments/assets/0e6af492-0188-4d44-9278-854466828890" />

Now if we check the status of the SQL Tuning task it will show completed.

Step 8: Now we need to generate the report for the SQL tuning task named as **"SQL_TUNING_TASK_fg0r96xyms1dc"**. We need to do it with the command below.

code:
```
select DBMS_SQLTUNE.report_tuning_task('SQL_TUNING_TASK_fg0r96xyms1dc') as recommendations from dual;
```

<img width="1131" height="748" alt="image" src="https://github.com/user-attachments/assets/c706b29b-243f-47f5-9bd4-f2b94d00961b" />

<img width="920" height="496" alt="image" src="https://github.com/user-attachments/assets/e6189146-aec4-49b0-898b-3359bed6a509" />

So, according to the report, we don't have the stats gathered for whale users sha_table named table. 

Step 9: So we will gather the statistics. Even the command we need to use to gather stats has been given in our report.

<img width="880" height="391" alt="image" src="https://github.com/user-attachments/assets/b950b336-d20c-46c6-9444-47e722215fcd" />

code:
```
execute dbms_stats.gather_table_stats(ownname => 'WHALE', tabname =>'SHA_TABLE', estimate_percent => DBMS_STATS.AUTO_SAMPLE_SIZE, method_opt => 'FOR ALL COLUMNS SIZE AUTO');
```

<img width="1636" height="123" alt="image" src="https://github.com/user-attachments/assets/231caba1-84e9-4dfa-9c7e-c6ebd7a008c7" />

Step 10: Now if we need to check SQL Tuning Report after the query, then we need to generate the SQL Tuning task again. But first we need to drop it. **If not then it will continue to show the previous report.**

Code for dropping the SQL Tuning Task.

code:
```
execute dbms_sqltune.drop_tuning_task ('SQL_TUNING_TASK_fg0r96xyms1dc');
```

<img width="732" height="131" alt="image" src="https://github.com/user-attachments/assets/4b26f4cd-ba8f-4307-961b-3c6873e5514e" />

Step 11: Now run these steps again to generate SQL Tuning task again.

code:
```
declare
task_nm varchar2(100);
begin 
task_nm := dbms_sqltune.create_tuning_task(SQL_ID=> 'fg0r96xyms1dc', TASK_NAME => 'SQL_TUNING_TASK_fg0r96xyms1dc');
end; 
```

code:
```
select task_name, status from dba_advisor_log where task_name = 'SQL_TUNING_TASK_fg0r96xyms1dc';
```

code:
```
exec dbms_sqltune.execute_tuning_task (TASK_NAME => 'SQL_TUNING_TASK_fg0r96xyms1dc');
```

code:
```
select task_name, status from dba_advisor_log where task_name = 'SQL_TUNING_TASK_fg0r96xyms1dc';
```

<img width="1386" height="747" alt="image" src="https://github.com/user-attachments/assets/a62b203d-c599-4e06-b2f6-4ac298bcc452" />

Step 12: Now we make the SQL report again.

code:
```
select DBMS_SQLTUNE.report_tuning_task('SQL_TUNING_TASK_fg0r96xyms1dc') as recommendations from dual;
```

<img width="1092" height="568" alt="image" src="https://github.com/user-attachments/assets/d6adcc81-3482-48fa-ae98-8f73d679a693" />

See now there are no recommendations to improve.

## What is SQL plan baseline?

**Ans:** A SQL Plan Baseline is a mechanism in Oracle that helps ensure a SQL statement continues to use a known, accepted execution plan, even when the optimizer finds a different plan.

## SQL Tuning Advisory report 2

Step 1: Create a table named shatable in whale user which has 150000 rows.

code:
```
create table shatable (id number(10), name varchar2(10));
```

code:
```
insert into whale.shatable (id, name) select level, dbms_random.string('A',10) from dual connect by level <= 150000;
```

code:`commit;`

Step 2: Now we run a query.

code:
```
select * from whale.shatable where rownum<10
```

code:
```
select * from whale.shatable where id=1103
```

Step 3: Now we find the SQL id of this query "select * from whale.shatable where id=1103".

code:
```
select sql_id, sql_text from v$sql where sql_text like 'select * from whale.shatable where %';
```

<img width="923" height="136" alt="image" src="https://github.com/user-attachments/assets/f99ba05d-8083-4019-a155-d3b237cedae3" />

Step 4: Now we generate a SQL tuning plan, execute it and generate a report of SQL tuning advisory plan.

code:
```
declare
    task_nm varchar2(100); 
    begin 
    task_nm := dbms_sqltune.create_tuning_task(SQL_ID=> '5u8x37atuyp1g', TASK_NAME => 'SQL_TUNING_TASK_5u8x37atuyp1g');
    end;
    /
```

<img width="1140" height="161" alt="image" src="https://github.com/user-attachments/assets/857e7070-1ffc-45dc-ba9f-30281b7bd9de" />

code:
```
exec dbms_sqltune.execute_tuning_task (TASK_NAME => 'SQL_TUNING_TASK_5u8x37atuyp1g');
```

code:
```
select task_name, status from dba_advisor_log where task_name = 'SQL_TUNING_TASK_5u8x37atuyp1g';
```

<img width="1322" height="406" alt="image" src="https://github.com/user-attachments/assets/b19a2633-41fd-4490-a6ac-ec87bc3b34be" />

code:
```
select DBMS_SQLTUNE.report_tuning_task('SQL_TUNING_TASK_5u8x37atuyp1g') as recommendations from dual;
```

<img width="1128" height="362" alt="image" src="https://github.com/user-attachments/assets/d7589d26-0213-4c9e-b9b7-2bd290119669" />

There are two recommendation for us to improve our SQL query execution according to the Sql Tuning Advisory Report.

<img width="941" height="767" alt="image" src="https://github.com/user-attachments/assets/ef321c0e-fda5-40a3-97bd-ee49548ae11f" />

One is gather statistics and index creation. So I perform them and do it.

<img width="1659" height="197" alt="image" src="https://github.com/user-attachments/assets/50ac2829-5d3c-4679-99bc-826a4ff60dbe" />

Step 5: Then I repeat the process again, delete the SQL Tuning plan, make a new plan, execute the plan and generate a report.

code:
```
execute dbms_sqltune.drop_tuning_task ('SQL_TUNING_TASK_5u8x37atuyp1g');
```

code:
```
DECLARE
    task_nm VARCHAR2(100);
BEGIN
    task_nm := DBMS_SQLTUNE.CREATE_TUNING_TASK(
        SQL_ID    => '5u8x37atuyp1g',
        TASK_NAME => 'SQL_TUNING_TASK_5u8x37atuyp1g'
    );
    DBMS_OUTPUT.PUT_LINE('Task Name: ' || task_nm);
END;
```

code:
```
exec dbms_sqltune.execute_tuning_task (TASK_NAME => 'SQL_TUNING_TASK_5u8x37atuyp1g');
```

code:
```
select DBMS_SQLTUNE.report_tuning_task('SQL_TUNING_TASK_5u8x37atuyp1g') as recommendations from dual;
```

<img width="725" height="99" alt="image" src="https://github.com/user-attachments/assets/f8b3022c-199a-46f8-b12c-7e8ae2e875d4" />

<img width="485" height="277" alt="image" src="https://github.com/user-attachments/assets/d868028f-0d56-47ff-9bd6-14cc9e6eebd5" />

<img width="1532" height="659" alt="image" src="https://github.com/user-attachments/assets/f6ba39a0-f398-4249-8b3a-4ed01c6beb51" />

This time it is asking for creating a SQL baseline.

<img width="976" height="677" alt="image" src="https://github.com/user-attachments/assets/60415cbb-9fd4-47cd-9241-a81484be34ed" />

Step 6: Creating SQL baseline using the recommended query.

<img width="976" height="677" alt="image" src="https://github.com/user-attachments/assets/db47c5d5-3527-4bbd-9c31-d7d084771857" />

code:
```
execute dbms_sqltune.create_sql_plan_baseline(task_name =>'SQL_TUNING_TASK_5u8x37atuyp1g', owner_name => 'WHALE',plan_hash_value => 2499017341);
```

<img width="1384" height="103" alt="image" src="https://github.com/user-attachments/assets/a71e0834-760d-482f-aac2-6a43b766af05" />

Step 7: The process of dropping the SQL tuning task, then creating it, declaring it and showing the result is done again. This time we need to accept a SQL profile.

<img width="752" height="651" alt="image" src="https://github.com/user-attachments/assets/1638047c-a8c3-4e1f-82b6-520501d95088" />

code:
```
execute dbms_sqltune.accept_sql_profile(task_name =>'SQL_TUNING_TASK_5u8x37atuyp1g', task_owner => 'WHALE', replace=> TRUE);
```

<img width="1200" height="115" alt="image" src="https://github.com/user-attachments/assets/40e6b466-505b-4d84-829d-d705d9555da7" />

Step 8: Now we repeat the process again, and this time we see we are needed to create SQL baseline again. This will repeat because we haven't executed the query again after all the changes we did.

<img width="1012" height="912" alt="image" src="https://github.com/user-attachments/assets/7b5f9e10-bc41-4129-89eb-e8c4be65c742" />

So we drop the task and execute the query again. Then we create the SQL tuning task, execute it and generate its report.

code:
```
execute dbms_sqltune.drop_tuning_task ('SQL_TUNING_TASK_5u8x37atuyp1g');
```

code:
```
select * from whale.shatable where id=1103;
```

code:
```
 DECLARE
    task_nm VARCHAR2(100);
BEGIN
    task_nm := DBMS_SQLTUNE.CREATE_TUNING_TASK(
        SQL_ID    => '5u8x37atuyp1g',
        TASK_NAME => 'SQL_TUNING_TASK_5u8x37atuyp1g'
    );
    DBMS_OUTPUT.PUT_LINE('Task Name: ' || task_nm);
END; 
```

code:
```
exec dbms_sqltune.execute_tuning_task (TASK_NAME => 'SQL_TUNING_TASK_5u8x37atuyp1g');
```

<img width="968" height="617" alt="image" src="https://github.com/user-attachments/assets/973f2f2c-e3db-4e26-81d5-ba5902ba3dcc" />

code:
```
select DBMS_SQLTUNE.report_tuning_task('SQL_TUNING_TASK_5u8x37atuyp1g') as recommendations from dual;
```

<img width="1228" height="894" alt="image" src="https://github.com/user-attachments/assets/7ea57573-8d97-458e-9a31-51e572f0d379" />

<img width="893" height="217" alt="image" src="https://github.com/user-attachments/assets/db70ac02-f7db-41e7-aaeb-76a990fda924" />

See this time there is no recommendations.