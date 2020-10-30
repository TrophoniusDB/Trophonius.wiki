# User Manual - version 0.1.9

## Quick start

### Help
> \h

### Create database
> create database _name_

### List Databases
> \l

or

> show databases

### Connect to a database
> use _dbname_

### Describe database
> \db _dbname_

or

> describe database _dbname_

or, if already connected to a database

> \db

### Describe database with table structures

> \db+ _dbname_

or

> describe full database _dbname_

or, if already connected to a database

> \db+


### Create table
> create table <name> (_fieldname_ _datatype_, _fieldname_, _datatype_....)

### Describe table
> \dt _tablename_

or

> describe _tablename_

### Insert new row
> insert into _tablename_ (_fieldname_,_fieldname_...) values (_value1_, _value2_...)

### Select

> select * from _name_

> select * from _name_ limit _num_

> select * from _name_ limit _num_ offset _num_

> select _field1_, _field2_ ... from _name_

> select _field2_, _field1_... from _name_

> select * from _name_ where _field1_ = _value_

> select * from _name_ where _field1_ > _value_

> select * from _name_ where _field1_ < _value_

> select * from _name_ where _field1_ != _value_  

### Alter table
> Alter table _name_ add _fieldname_ _datatype_

### Drop table
> drop table _name_

### Drop database
> drop database _name_

## Data Types
* int
> 32 bit Integer 
* bigint
> 64 bit Integer
* float
> >Single precision decimal
* decimal
> Double precision decimal
* text
> All text or String fields - includes types char and varchar
* date
> Date without time. Format: yyyy-mm-dd
* datetime
> Date with time. Format: YYYY-MM-DDThh:mm:ss


## Other commands

### Toggle timing on/off
> \timing

Timing shows the execution time in milliseconds for select statementes, imports from sql file etc.

### Show loggs
> \logg

### Import insert statements from file to a table in the current database
< \i _filename_

The file must consist of one complete insert statement per line.

### Exit program 
> \q





