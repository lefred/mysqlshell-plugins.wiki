# schema
```
NAME
      schema - Schema management and utilities.

SYNTAX
      ext.schema

DESCRIPTION
      A collection of schema management tools and related utilities that work
      on schemas
```
## methods

### deleteProcedures

Delete stored procedures.

```
ext.schema.deleteProcedures([schema][, routine][, session])
```
* schema: String. The schema which to delete the stored procedures from.
* routine: String. The routine/procedure to be deleted..
* session: Object. The session to be used on the operation.

```
 JS  ext.schema.deleteProcedures('test')
Total dropped: 1
```

### showDefaults

Lists the default values of each column in a table

```
ext.schema.showDefaults(table[, schema][, session])
```

* table: String. Table name to use.
* schema: String. Schema to use.
* session: Object. The session to be used on the operatio

```
 JS  ext.schema.showDefaults('default_test', 'test')
+--------------------------------+-----------------+----------------------------------------------------+---------------------------+
| ColumnName                     | Type            | Default                                            | Example                   |
+--------------------------------+-----------------+----------------------------------------------------+---------------------------+
| bi_col_exp                     | bigint(20)      | (8 * 8)                                            | 64                        |
| d_col                          | date            | curdate()                                          | 2020-08-01                |
| d_col_exp                      | date            | (curdate() + 8)                                    | 20200809                  |
| dt_col                         | datetime        | CURRENT_TIMESTAMP                                  | 2020-08-01 00:06:23       |
| vc_col_exp                     | varchar(20)     | concat(_utf8mb4'test',_utf8mb4'test')              | testtest                  |
+--------------------------------+-----------------+----------------------------------------------------+---------------------------+
Total: 5
```
### showInvalidDates

Show Invalide Dates

```
ext.schema.showInvalidDates([table][, schema][, session])
```

* table: String. The table to check
* schema: String. The schema to check.
* session: Object. The session to be used on the operation.

``` JS  ext.schema.showInvalidDates()
+--------------------------------+-----------------+------------+-----------------+
| Schema and Table               | Column          | Type       | # Invalid       |
+--------------------------------+-----------------+------------+-----------------+
| dates.new_table                | date_table      | date       | 2               |
+--------------------------------+-----------------+------------+-----------------+
| dates.new_table_default        | date_table      | date       | 4               |
+--------------------------------+-----------------+------------+-----------------+

 JS  \sql select date_table from dates.new_table;
+------------+
| date_table |
+------------+
| 0000-00-00 | <--
| 2000-00-00 |
| 0000-00-00 | <--
+------------+
```

### showProcedures

Lists all stored procedures.

```
ext.schema.showProcedures([schema][, session])
```

* schema: String. The schema which to list the stored procedures from.
* session: Object. The session to be used on the operation.

```
 JS  ext.schema.showProcedures('test')
+--------------+
| ROUTINE_NAME |
+--------------+
| p1           |
+--------------+
```