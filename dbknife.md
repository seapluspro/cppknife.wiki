# dbknife

## Objectives
That program allows database administration for Mysql (Mariadb) and Postgres.

## Examples

```
# Create a mysql database "dbwiki" and the administrator user "jonny" with passwd "TopSecret":
dbknife create-db --driver=mysql --user=jonny:TopSecret --administrator dbwiki

# Describe the postgresql database "dbstock":
dbknife info --driver=postgres dbstock
# Describe the table "persons" in the mysql database "mycompany" with details:
dbknife info --details --driver=mysql mycompany.persons

# show all databases, the system databases too:
dbknife list-dbs --systems --driver=mysql
# show the databases matching the pattern "db*":
dbknife list-dbs --driver=mysql --pattern=db*

# Describe the usage:
dbknife --help
```

## Usage

```
dbknife [<options>]  MODE
    Database management and more
  -?,--help
    Shows the usage information., e.g. --help -?
  -l LOG-LEVEL,--log-level=LOG-LEVEL
    Log level: 1=FATAL 2=ERROR 3=WARNING 4=INFO 5=SUMMARY 6=DETAIL 7=FINE 8=DEBUG, e.g. --log-level=123 -l0
  -v,--verbose
    Show more information, e.g. --verbose -v
  --examples
    Show usage examples, e.g. --examples --examples --examples --examples --examples
  MODE
    What should be done:
    create-db
      Create a database and a user
    info
      Create a database and a user
    list-dbs
      List all databases.
dbknife create-db [<options>]  DATABASE
    Create a database and a user
  -?,--help
    Shows the usage information., e.g. --help -?
  -d DRIVER,--driver=DRIVER
    The DBMS system: mysql, e.g. --driver=mydata
  -u USER,--user=USER
    Create a user. Format: <username>:<password>, e.g. --user=jonny:TopSecret
  -a,--administrator
    Sets the user rights as administrator., e.g. --administrator -a
  -r,--read-only
    Sets the user rights for read only access., e.g. --read-only -r
  DATABASE
    Name of the database., e.g. mydata
dbknife info [<options>]  WHAT
    Create a database and a user
  -?,--help
    Shows the usage information., e.g. --help -?
  -d DRIVER,--driver=DRIVER
    The DBMS system: mysql, e.g. --driver=mydata
  -t,--detail
    Show more information, e.g. --detail -t
  WHAT
    Defines what should be described. Format: <db>[.<table>, e.g. dbwarehouse dbwarehouse.users
dbknife list-dbs    List all databases.
  -?,--help
    Shows the usage information., e.g. --help -?
  -s,--system
    Lists the system database too., e.g. --system -s
  -d DRIVER,--driver=DRIVER
    The DBMS system: mysql, e.g. --driver=mydata
  -p PATTERN,--pattern=PATTERN
    Only dbs matching that pattern will be listed, e.g. --pattern=*person*
+++ help requested
```
