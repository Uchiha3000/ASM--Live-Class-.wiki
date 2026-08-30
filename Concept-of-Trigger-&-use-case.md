# Concept of Trigger & use case 

Suppose we have a table and we want to know if anyone made changes in the table data or not. We can track it using auditing.

So we will create a audit table, so any changes made in the table will be captured in the audit table.

Step 1: We make a table.

<img width="727" height="486" alt="image" src="https://github.com/user-attachments/assets/fc0beab2-b593-4b68-8c13-60ea7ce8a27b" />

Step 2: We make an audit table. 

<img width="978" height="250" alt="image" src="https://github.com/user-attachments/assets/c49f4610-8fca-4d4c-87e2-568d2684ad8c" />

Step 3: Now we will create a trigger.

<img width="447" height="65" alt="image" src="https://github.com/user-attachments/assets/2628c755-0016-4b6a-bb81-104f36553d85" />

<img width="1407" height="603" alt="image" src="https://github.com/user-attachments/assets/57ebe548-6fca-40f4-84f3-7755af47a010" />

Step 4: Now we will check the trigger.

<img width="1183" height="363" alt="image" src="https://github.com/user-attachments/assets/e63674d8-5aad-4570-8bbd-88676c178f28" />

See it is enabled.

Step 4: Now we make changes in the table and commit them.

<img width="407" height="266" alt="image" src="https://github.com/user-attachments/assets/972783e8-17a2-4082-b54b-93780fee5029" />

Step 5: Now we can check the audit table to see who made the changes and what they are.

code:
```
select * from emp_salary_audit;
```

<img width="1341" height="285" alt="image" src="https://github.com/user-attachments/assets/0417d8fc-5a46-4e33-9e61-75204c74fb92" />

Now we can see that the old salary which was 50000, was changed to 55000 by testdba.

Step 6: Since our work is done we can even drop this table.

<img width="636" height="217" alt="image" src="https://github.com/user-attachments/assets/b984c125-6300-4ac9-81b5-95887b276f23" />
