```
sudo apt update
sudo apt -y upgrade
```
### Now that we have updated and rebooted our system, let’s add the APT repository required to pull the packages form the PostgreSQL repository

```
sudo apt -y install vim bash-completion wget
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
```

### After importing GPG key, add repository contents to your Ubuntu 20.04|18.04 system:
`echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" |sudo tee  /etc/apt/sources.list.d/pgdg.list`

### The repository added contains many different packages including third party addons. They include:
`postgresql-client`
`postgresql`
`libpq-dev`
`postgresql-server-dev`
`pgadmin packages`
`sudo apt update`

### The run the commands below to install PostgreSQL 13 on Ubuntu 20.04 | 18.04 Linux system.**
```
sudo apt install postgresql-13 postgresql-client-13
```

### The PostgreSQL service is started and set to come up after every system reboot

```
systemctl status postgresql.service 
systemctl status postgresql@13-main.service 
systemctl is-enabled postgresql
```

### Test PostgreSQL Connection

```
sudo su - postgres
psql -c "alter user postgres with password 'StrongAdminP@ssw0rd'"
psql
```
-----------------------------------------------------------
### Install openstreetmap-website
https://github.com/openstreetmap/openstreetmap-website/blob/master/INSTALL.md

### Create the databases

To create the three databases - for development, testing and production - run:

```
bundle exec rake db:create
```

### PostgreSQL Btree-gist Extension

We need to load the `btree-gist` extension, which is needed for showing changesets on the history tab.

```
psql -d openstreetmap -c "CREATE EXTENSION btree_gist"
```

### PostgreSQL Functions

We need to install some special functions into the PostgreSQL database:

```
psql -d openstreetmap -f db/functions/functions.sql
```
### Install postgis for postgresql 13 - fix error geonode...

```
sudo apt install postgis postgresql-13-postgis-3
```
### Restore file backup

```
pg_restore --host "localhost" --port "5432" --username "postgres" --password  --role "maptile" --dbname "openstreetmap" --verbose "/home/cuong/Downloads/202104172028.backup"
```

### Database structure

To create all the tables, indexes and constraints, run:

```
bundle exec rake db:migrate
```


