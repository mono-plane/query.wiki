# An example how to use the CLI

(This assumes you are using the the example server distribution)

```
hbraun:~/server/target/wildfly-8.2.0.Final (master)$ ./bin/mono-cli.sh --server http://localhost:8180
presto:default> 
```

## Inline Help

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

An detailed explanation of the support commands and SQL syntax can be found on the [Prestodb Homepage](https://prestodb.io/docs/current/)

## Basic Queries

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

Query 20150324_145143_00020_m9jff, FINISHED, 1 node
Splits: 259 total, 259 done (100.00%)
0:01 [391 rows, 391B] [734 rows/s, 734B/s]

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

Query 20150324_144909_00016_m9jff, FINISHED, 1 node
Splits: 2 total, 2 done (100.00%)
0:00 [11 rows, 2.05KB] [98 rows/s, 18.4KB/s]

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

Query 20150324_144935_00017_m9jff, FINISHED, 1 node
Splits: 101 total, 101 done (100.00%)
0:00 [323 rows, 323B] [740 rows/s, 740B/s]
```

## Advanced queries

```
presto:wildfly> select cast(avg(n_value) as bigint) / 1024 from data where metric ='radio-86rk.heap-memory-usage';
 _col0  
--------
 132085 
(1 row)

Query 20150324_145113_00019_m9jff, FINISHED, 1 node
Splits: 258 total, 258 done (100.00%)
0:00 [376 rows, 376B] [1.29K rows/s, 1.26KB/s]
```