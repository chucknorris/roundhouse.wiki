# Oracle
RoundhousE integrates with Oracle. 
## Batch Splits
Put a ; on a single line where you want to split and it will work.
### Batch split example
The following ; would cause a batch split:
```sql
CREATE TABLE Timmy
(
  ID  Number(19,0) NOT NULL
  ,dude varchar(50) NULL
)
;
ALTER TABLE Timmy ADD (PRIMARY KEY(id))
```

None of the following statement is split:
```sql
begin
Insert into Table (column1,column2) values (value1,value2);
Insert into Table (column1,column2) values (value1,value2);
Insert into Table (column1,column2) values (value1,value2);
Insert into Table (column1,column2) values (value1,value2);
end;
```