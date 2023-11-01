Welcome to the SQL-Project1-LHL wiki!
![schema](https://github.com/Zarmeena667/SQL-Project1-LHL/assets/145514413/9366e699-1348-48c6-b63a-78f7dd665fbf)

Schema Notes

As you’ll see in my schema, I have not defined any relationships between the tables, and it is because I am not convinced the tables contain any primary keys. I have tested the following columns within tables to identify if any relationships exit. 

Test 1:  all_sessions table, ‘fullvisitorid’ column

Column ‘fullvisitorid’ is common to two tables and one would assume it’s the primary key in one table and foreign key in the other. 
I tested my hypothesis using the codes below: 

Query 1. 
```sql
SELECT * 
FROM all_sessions
```
This query retrieves a result set for about 15134 rows

Query 2.

``` sql
   SELECT * 
   FROM all_sessions 
   WHERE fullvisitorid IS NULL
```
This query retrieves no result meaning there are no fullvisitorid values that are null.

Query 3.

```sql
    SELECT distinct fullvisitorid
    FROM all_sessions
```
This query retrieves a result set of 14223 values. 


This test proves that there are duplicate values in the fullvisitorid column and therefore it cannot be the primary key to the sessions table. 

Test 2: analytics table

I conducted a similar test for analytics table which also contains the fullvisitorid column. There were about 4301122 rows of which only 120018 had unique values and there were no nulls. Thereby I concluded that this column cannot serve the primary key for analytics table. 

I didn’t add auto incrementing primary keys to the table as I didn’t feel the need and thought I’d be able to do that better if I have the business rule for database design. 

A similar test was performed for products table, sales_by_sku and sales_report.
```sql
select * from products
where sku = 'GGOEYAXR066128'

select * from sales_by_sku
where productsku = 'GGOEYAXR066128'

select * from sales_report
where productsku = 'GGOEYAXR066128'

select * from products
where sku = 'GGOEGAAX0318'
select distinct sku from products

select * from sales_by_sku
where productsku = 'GGOEGAAJ073416'
```    

