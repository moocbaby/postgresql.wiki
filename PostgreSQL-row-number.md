作者：moocbaby（handan)

日期：2019-01-19

标签：postgreSQL, row number
-------------------------------------------------------------
PosrgreSQL row number 查询语句如下：

Select row_number() over() from table_name;

或者

Select row_number() over(order by t.a desc) from from table_name t;