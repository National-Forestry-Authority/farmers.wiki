## Download a database backup
### Set up access to cloud storage
* Download Minio IO client MinIO Client from https://github.com/minio/mc
* Ask admin for your access key and secret key
* Create an NFA alias with 
```
mc alias set nfa https://s3.eu-central-2.wasabisys.com/  <YOUR-ACCESS-KEY> <YOUR-SECRET-KEY>
```
### List and download backups

* List recent backups with 
```
mc ls nfa/nfa-backup/nfa01.nfa.go.ug/farmers.nfa.go.ug
```
* Choose the backup you want and download it, for example
```
mc cp nfa/nfa-backup/nfa01.nfa.go.ug/farmers.nfa.go.ug/backup-2023-01-26T03-00-00.tar.gz .
```
* Extract the backup files to a backup directory:
```
tar xvf backup-2023-01-26T03-00-00.tar.gz
```
* The backup doesn't contain a sql file that can be used to import the db into drupal. To generate a sql file run
```
docker run --rm --name nfa_backup_db -v [absolute-path-to-backup]:/var/lib/mysql -e MARIADB_ALLOW_EMPTY_ROOT_PASSWORD=1 -d mariadb:10.10
```
```
(docker exec -i nfa_backup_db mysqldump -u drupal -pdrupal drupal) > db.sql
```
```
docker rm -f nfa_backup_db
```
You can now import the database to drupal using your favourite method, for example
```
ddev import-db < db.sql
```

## On-the-fly Backups
We can login to the host machine via ssh with
```
ssh USERNAME@154.72.199.254
```
**Note** for this to work your public cert have to have been uploaded to the host. Ask an admin about this.

A user with sudo permissions on docker can use the database containers to pull and load dumps.

Login to the server with
```
ssh USERNAME@154.72.199.254
```

```
cd ~
PROJECT=farmers
sudo docker exec -it \
  ${PROJECT}-db-1 \
    mysqldump -u drupal -pdrupal drupal --opt --single-transaction \
  > ${PROJECT}_$(date +%Y%m%d).sql
```

Exit, and use `scp`to download the dump.

```
scp USERNAME@154.72.199.254:PATH-TO-DUMP-FILE .
```

[PDF version of instructions](https://github.com/National-Forestry-Authority/farmers/files/14508493/nfa-backup-reload.pdf)
