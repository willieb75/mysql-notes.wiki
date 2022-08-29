# Welcome to the mysql-notes wiki!

### Select Database
~~~~sql
use <database>;
~~~~

### List Tables
~~~~sql
show tables;
~~~~

### Display columns
~~~~sql
show columns from <database>.<table>;
~~~~

> if database is selected<br>
~~~~sql
show columns from <table>;
~~~~


### Connect to database through docker
```sh
docker exec -it mdb mariadb --user root -pPassword123!
```