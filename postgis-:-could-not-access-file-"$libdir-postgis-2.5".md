# postgis Error while migrating a django db

`django.db.utils.OperationalError: could not access file "$libdir/postgis-2.5": No such file or directory`

# Error while creating an postgis extension in postgres

`ERROR:  could not access file "$libdir/postgis-2.5": No such file or directory`

#### reproduce

`sudo systemctl start postgresql`

`sudo -u postgres psql`

`\l`

`\c <db-name>`

`CREATE EXTENSION postgis;`

### Tried Commands :

`sudo apt install postgresql-<version>-postgis-scripts`

but got same error even after above commands

# Solution : Debian Buster 

` sudo apt-get install postgis`

> source : https://gis.stackexchange.com/a/292815/165975