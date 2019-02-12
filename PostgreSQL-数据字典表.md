Author: moocbaby
Date: 2019-2-12
标签：数据字典表，pg_class，pg_attribute

-----------------------------------------------------
# pg_attribute 列信息
## attrelid 表名，关联 pg_class.oid 
## atttypid 数据类型，关联 pg_type.oid
## attlen 数据长度，同 pg_type.typlen
## attname 列名
## attnum 列序号
## attnotnull 列是否空，true：not null；false：null

# pg_class 表信息
## relname 表名


# pg_type 数据类型 
## typename 数据类型名

# pg_constraint 约束
## contype 'p'主键
## conkey 是一个数组，如{1}或者{1,2},可以用unnest(conkey)函数将数组分开，然后关联pg_attribute.attnum 获取键对应的列
## conrelid 关联 pg_class.oid

