# Connect to PostgreSQL on the VM

On the VM, PostgreSQL uses the system users to manage its permissions, so first we need to become the `postgres` user, then run the `psql` command, like this:

```
sudo -u postgres psql
```

You'll need to set the password if you want to be able to log in using the pgadmin web tool (for demo purposes, I set mine to "password").  The command to change your password is:

```
\password
```

## Import the Pagila Sample Dataset

First create the database:

`create database pagila;`

Next, put the data in it from CLI (schema first, then data):

```
sudo -u postgres psql pagila < ~/sample-data/pagila-0.10.1/pagila-schema.sql
sudo -u postgres psql pagila < ~/sample-data/pagila-0.10.1/pagila-data.sql
```

## The PHPPGAdmin Web Interface

Should be here (on your host machine): http://localhost:8088/phppgadmin

Log in with `postgres` and whatever you set your password to.

## Other Resources

See also: the [[PostgreSQL Cheatsheet]]

