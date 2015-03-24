# An example how to use the CLI

(This assumes you are using the the example server distribution)

```
hbraun:~/server/target/wildfly-8.2.0.Final (master)$ ./bin/mono-cli.sh --server http://localhost:8180
presto:default> 
```

## Getting Started

```
presto:default> help

Supported commands:
QUIT
EXPLAIN [ ( option [, ...] ) ] <query>
    options: FORMAT { TEXT | GRAPHVIZ }
             TYPE { LOGICAL | DISTRIBUTED }
DESCRIBE <table>
SHOW COLUMNS FROM <table>
SHOW FUNCTIONS
SHOW CATALOGS
SHOW SCHEMAS
SHOW TABLES [LIKE <pattern>]
SHOW PARTITIONS FROM <table> [WHERE ...] [ORDER BY ...] [LIMIT n]
USE [<catalog>.]<schema>
```

> An detailed explanation of the support commands and SQL syntax can be found on the [Prestodb Homepage](https://prestodb.io/docs/current/)

## Basic Queries

Chose the default monoplane catalog and schema:
```
presto:default> use monoplane.wildfly;

```
presto:wildfly> select distinct(metric) from data;
              metric              
----------------------------------
 radio-86rk.thread-count          
 radio-86rk.heap-memory-usage     
 radio-86rk.non-heap-memory-usage 
(3 rows)

```
presto:wildfly> show columns from data;
     Column     |  Type   | Null | Partition Key | Comment 
----------------+---------+------+---------------+---------
 tenant_id      | varchar | true | true          |         
 type           | bigint  | true | true          |         
 metric         | varchar | true | true          |         
 interval       | varchar | true | true          |         
 dpart          | bigint  | true | true          |         
 time           | varchar | true | false         |         
 availability   | varchar | true | false         |         
 data_retention | bigint  | true | false         |         
 m_tags         | varchar | true | false         |         
 n_value        | double  | true | false         |         
 tags           | varchar | true | false         |         
(11 rows)

```

```
presto:wildfly> select metric,n_value from data limit 10;
              metric              |   n_value    
----------------------------------+--------------
 radio-86rk.non-heap-memory-usage | 1.35603824E8 
 radio-86rk.non-heap-memory-usage | 1.35479048E8 
 radio-86rk.non-heap-memory-usage | 1.35431656E8 
 radio-86rk.non-heap-memory-usage | 1.35431656E8 
 radio-86rk.non-heap-memory-usage | 1.35415016E8 
 radio-86rk.non-heap-memory-usage | 1.35413448E8 
 radio-86rk.non-heap-memory-usage | 1.35413448E8 
 radio-86rk.non-heap-memory-usage | 1.35395552E8 
 radio-86rk.non-heap-memory-usage | 1.34922904E8 
 radio-86rk.non-heap-memory-usage | 1.34872488E8 
(10 rows)
```

## Advanced queries

```
presto:wildfly> select cast(avg(n_value) as bigint) / 1024 as heap_in_mb from data where metric ='radio-86rk.heap-memory-usage';
 heap_in_mb  
--------
 132085 
(1 row)

```