# innodb

```
NAME
      innodb - InnoDB management and utilities.

SYNTAX
      ext.innodb

DESCRIPTION
      A collection of InnoDB management tools and related utilities that work
      on InnoDB Engine
```

More info on https://lefred.be/content/mysql-shell-plugins-innodb/

## methods

### getAlterProgress

Prints InnoDB Alter progress info

```
ext.innodb.getAlterProgress([format][, session])
```

* format: String. Output format (default is table)
* session: Object. The session to be used on the operation.

```
 JS  ext.innodb.getAlterProgress()
The consumer for 'events_stages_current' is not enabled, 
do you want to enabled it now ? (y/N) y

 JS  ext.innodb.getAlterProgress()
+-----------+----------------------------------------------+------------------------------------------------------+----------------+----------------+--------------+------------+-----------+
| THREAD_ID | SQL_TEXT                                     | State                                                | WORK_COMPLETED | WORK_ESTIMATED | CompletedPct | StartedAgo | Memory    |
+-----------+----------------------------------------------+------------------------------------------------------+----------------+----------------+--------------+------------+-----------+
|        51 | alter table pktest add index name_idx2(name) | stage/innodb/alter table (read PK and internal sort) |           3980 |          58639 |        6.79% |     2.42 s | 20.05 MiB |
+-----------+----------------------------------------------+------------------------------------------------------+----------------+----------------+--------------+------------+-----------+

 JS  ext.innodb.getAlterProgress('vertical')
*************************** 1. row ***************************
     THREAD_ID: 51
      SQL_TEXT: alter table pktest add index name_idx2(name)
         State: stage/innodb/alter table (read PK and internal sort)
WORK_COMPLETED: 22874
WORK_ESTIMATED: 58639
  CompletedPct:       39.01%
    StartedAgo:    10.27 s
        Memory: 22.10 MiB
```

### getAutoincFill

Prints information about auto_increment fill up

```
ext.innodb.getAutoincFill([percentage][, schema][, session])
```
* percentage: Integer. Only shows the tables where auto increments values are filled to at least % (default is 50)
* schema: String. Perform the check only in that specific schema
* session: Object. The session to be used on the operation.

More info at https://lefred.be/content/mysql-keep-an-eye-on-your-auto_increment-values/

```
 JS  ext.innodb.getAutoincFill()
Warning: information_schema_stats_expiry is set to 86400.
Do you want to change it ? (y/N) y
+--------------+------------+-------------+-----------+-------------+-------------+-----------+----------------+----------------------+
| TABLE_SCHEMA | TABLE_NAME | COLUMN_NAME | DATA_TYPE | COLUMN_TYPE | IS_UNSIGNED | MAX_VALUE | AUTO_INCREMENT | AUTO_INCREMENT_RATIO |
+--------------+------------+-------------+-----------+-------------+-------------+-----------+----------------+----------------------+
| imdb         | fillme     | id          | tinyint   | tinyint     |           0 |       127 |            127 | 100%                 |
+--------------+------------+-------------+-----------+-------------+-------------+-----------+----------------+----------------------+
```

### getFragmentedTables

Prints InnoDB fragmented tables

```
ext.innodb.getFragmentedTables([percent][, session])
```
* percent: Integer. Amount of free space to be considered as fragmented
* session: Object. The session to be used on the operation.

```
 JS  ext.innodb.getFragmentedTables()
Warning: information_schema_stats_expiry is set to 86400.
Do you want to change it ? (y/N) y
Don't forget to run 'ANALYZE TABLE ...' for a more accurate result.


```

### getFragmentedTablesDisk

Prints InnoDB fragmented tables with disk info

```
ext.innodb.getFragmentedTablesDisk([percent][, session])
```
* percent: Integer. Amount of free space to be considered as fragmented
* session: Object. The session to be used on the operation.

### getTablesInBP

Prints Tables in BP with some statistics

```
 JS  ext.innodb.getTablesInBP()
Processing, this can take a while (don't forget to run ANALYZE TABLE for accurate results)...
InnoDB Buffer Pool Size = 128.00 MiB (1 instance)
+----------------+-------+------------------+------------------+--------+
| Table Name     | Pages | Total Data in BP | Total Table Size | in BP  |
+----------------+-------+------------------+------------------+--------+
| `big`.`pktest` |  2327 | 36.36 MiB        | 455.78 MiB       |  7.98% |
+----------------+-------+------------------+------------------+--------+
```
