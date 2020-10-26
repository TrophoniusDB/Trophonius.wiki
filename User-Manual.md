# User Manual - version 0.1.8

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
> use <name>

### Describe database
> \db <<dbname>>

or

> describe database <name>


### Create table
> create table <name> (<fieldname> <datatype>, <fieldname>, <datatype>....)

### Describe table
> \dt tablename

or

> describe tablename

### Insert new row
> insert into <name> (<fieldname>,<fieldname>...) values (<value1>, value2>...)

### Select

> select * from <name>
> select * from <name> limit <num> offset <num>
> select * from <name> limit <num> 
> select * from <name> offset <num>
> select <field1>, <field2> ... from <name>
> select <field2>, <field1>... from <name>
> select * from <name> where <field1> = <value>
> select * from <name> where <field1> > <value>
> select * from <name> where <field1> < <value>
> select * from <name> where <field1> != <value>  

### Alter table
> Alter table <name> add <fieldname> <datatype>

### Drop table
> drop table <name>

### Drop database
> drop database <name>

## Data Types
* int
* decimal
* float
* text
* date
* datetime



## Other commands

### Toggle timing on/off
> \timing

### Show loggs
> \logg

### Exit program 
> \q





