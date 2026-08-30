# Discussion on Row Chaining & Row Migration

## Define the following:-

### **ROWNUM** 

ROWNUM is a pseudocolumn that gives a number to rows as Oracle returns them from a query. It is automatically generated; think of it as serial numbers for the rows in a table.

### **ROWID** 

ROWID is a pseudocolumn that represents the physical address of a row in an Oracle database. It is a unique string column for each row; it is used for deleting duplicate data. For example, in a table there are two rows with exactly the same data; we need to clear the duplication. If we use the DELETE query normally, then both rows will be deleted, so we use ROWID, for this kind of deletion. It can also be used for select statements along with WHERE clause. **Remember we can't perform insert, update, delete on the ROWID column.**

Below you can see how ROWID and ROWNUM are used. Also remember to check them we need to mention them in the query, or else it won't show because they are hidden.

<img width="807" height="232" alt="image" src="https://github.com/user-attachments/assets/e53ae4c8-f678-4da2-b6d3-97f12aeddfa8" />

### **ROWCHAINING** 

In row chaining, Oracle Database stores the data for the row in a chain of one or more data blocks reserved for the segment. Row chaining most often occurs with large rows. 

<img width="470" height="315" alt="image" src="https://github.com/user-attachments/assets/f8017dac-9559-43db-b7e6-7aea1a0a0a92" />

It will get executed like this, since every row has a single rowid, then both the data block will have the same rowid. So when Oracle picks up the rowid it will pick up both the datablocks. Look and understand the diagram carefully. 

Rowchaining is not limited to 2 blocks, it will take as many blocks as it takes to fully store the data of the row.

### **ROWMIGRATION**

Row migration occurs when a row initially fits inside a data block, but later an UPDATE makes the row too large to fit in its original block.

Instead of splitting the row across blocks, Oracle moves the entire row to another data block where there is enough free space.

The original block keeps a pointer (forwarding address) to the row's new location.

Example

Suppose the database block size is 8 KB.

Initially:

<img width="382" height="195" alt="image" src="https://github.com/user-attachments/assets/5380c736-6719-4f8a-a721-14e9760ae879" />

The row fits comfortably in Block 10.

Now the application performs an update:

```
UPDATE employees
SET description = 'A very large amount of additional information...'
WHERE emp_id = 101;
```

The row becomes too large for the remaining space in Block 10.

Oracle moves the entire row:

<img width="607" height="248" alt="image" src="https://github.com/user-attachments/assets/90041a9c-aafe-4cf0-a788-a1618d12444d" />

So the original block contains a forwarding pointer, while the actual row is now in Block 25.

## Which situation calls for ROWCHAINING & ROWMIGRATION?

**Ans:** 

ROWCHAINING: Whenever a row is too large to fit in a single database block.

ROWMIGRATION: If a row already exists in a data block, but during UPDATE, if the row doesn't fit in the data block then it will go for ROWMIGRATION.

## Why is ROWMIGRATION considered better than ROWCHAINING?

**Ans:** Suppose there is a row of 12 KB; then it will take 3 data blocks of ROWCHAINING, but if the row is 6 KB, then it is better to perform ROWMIGRATION. The fewer blocks Oracle fetches, the better. 

