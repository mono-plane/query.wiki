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

## Running example queries

```
presto:default> use monoplane.wildfly;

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
