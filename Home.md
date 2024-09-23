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
docker run --rm --name nfa_backup_db -v [absolute-path-to-backup]/db-data:/var/lib/mysql -e MARIADB_ROOT_PASSWORD=any-passwd -d mariadb:10.10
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

## Refresh staging database
We can login to the host machine via ssh with
```
ssh cambrico@154.72.199.254
```
**Note** for this to work your public cert have to have been uploaded to the host. Ask a Cambrico admin about this.

Next, follow the instructions here to create a backup of production and upload it to staging:

https://gitlab.sbit.io/clients/cambrico/-/wikis/backup-reload#mysqldump

[PDF version of instructions](https://github.com/National-Forestry-Authority/farmers/files/14508493/nfa-backup-reload.pdf)
