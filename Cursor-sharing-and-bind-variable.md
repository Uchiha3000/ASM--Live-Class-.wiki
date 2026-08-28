# Cursor sharing and bind variable

## What is bind variable?

**Ans:** A bind variable is a placeholder used in a SQL statement for a value that will be supplied at runtime, instead of writing the actual value directly into the SQL.

To understand this simply, whenever we do a parsing activity, after a number of check execution plan is generated. As we know different query has different execution plans. For example, we are executing a query **'select * from emp where emp_id=3;'** after hard parsing the execution plan of the query is generated and that plan is stored in SQL area in Library Cache inside Shared Pool. 

Now for a query like this **'select * from emp where emp_id=4;'** the same steps are followed and the same execution plan is generated. Parsing is a costly process, now since the same type of parsing execution plan is stored in Shared Pool, the memory will be exhausted, which means SGA will be exhausted. Since it is the same type of parsing it can be avoided using the bind variable. Now the application team will make a query using the bind variable **'select * from emp where emp_id=: ;'**. Now this same execution plan will be executed no matter what the id in the query says. So this bind variable is created by the application team to aviod hard parsing.

## What do you understand by cursor sharing?

**Ans:** There are two types of cursor sharing:-

1. Exact 
1. Force