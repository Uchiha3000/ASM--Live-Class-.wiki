# Report Generation(AWR/ADDM/ASH)

## AWR Report Generation

Every file that we execute, like utlrp.sql, catalog.sql, catproc.sql, stays in this directory location **"$ORACLE_HOME/rdbms/admin/"**

code:
```
cd $ORACLE_HOME/rdbms/admin/
```

<img width="1816" height="812" alt="image" src="https://github.com/user-attachments/assets/86df4429-528d-4850-80b7-d67e186f8f41" />

There are more than 500+ files in this location.

So, for AWR report generation, we need the file named **awrrpt.sql**. It stands for **Automatic Workload Repository Report**.

<img width="695" height="487" alt="image" src="https://github.com/user-attachments/assets/dea5676e-830c-47b9-a600-4fc1ac4f1e7d" />

Step 1: Go to this file location.

code:
```
cd $ORACLE_HOME/rdbms/admin/
```

<img width="1816" height="812" alt="image" src="https://github.com/user-attachments/assets/86df4429-528d-4850-80b7-d67e186f8f41" />

Step 2: Next login to SQL prompt.

code: ``. oraenv``

code: ``prod``

code: ``sqlplus / as sysdba``

<img width="665" height="300" alt="image" src="https://github.com/user-attachments/assets/192f72b6-36a9-415b-9dc1-0b4011ba4dbd" />

Step 3: 