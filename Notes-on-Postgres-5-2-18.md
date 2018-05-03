mysql is lightly used for lightweight web applications and in order to have more interaction and more character types, we want to use postgres. It's mostly just direct sql. 

gcc is a view compiler it is the gnu c compiler that allows you to take c source code and compile it into a binary
postgres sql is our sql server

sudo postgresql-setup initdb-intializes the database

if we didn't do a - in sudo su - postgres, we will become the user but we won't have the user's startup scripts or environment.

to check to see if it's started we would use systemctl status PostgresSQL database server

Postgres really cares about semicolon

CREATE USER myprojectuser WITH PASSWORD 'password'; creates that role for us with the password passwd
then we alter the role.