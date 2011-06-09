# Oracle
RoundhousE integrates with Oracle. 
## Batch Splits
Put a ; on a single line where you want to split and it will work.
### Batch split example
```sql
CREATE TABLE Timmy
(
  ID  Number(19,0) NOT NULL
  ,dude varchar(50) NULL
)
;
ALTER TABLE Timmy ADD (PRIMARY KEY(id))
```