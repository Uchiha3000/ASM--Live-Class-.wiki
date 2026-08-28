# Cursor sharing and bind variable

## What is bind variable?

**Ans:** A bind variable is a placeholder used in a SQL statement for a value that will be supplied at runtime, instead of writing the actual value directly into the SQL.

To understand this simply, whenever we do a parsing activity, after a number of check execution plan is generated. As we know different query has different execution plans. For example, we are executing a query **'select * from emp where emp_id=3;'** after hard parsing the execution plan of the query is generated and that plan is stored in SQL area in Library Cache inside Shared Pool. 

Now for a query like this **'select * from emp where emp_id=4;'** the same steps are followed and the same execution plan is generated. 