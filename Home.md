# How to deploy to farmers staging environment

## Access the staging server
```
ssh farmers.cambrico.net
sudo su deploy
```

## Refresh the codebase

```
cd /data/sites/fmi-docker/src-nfa-fmis
git fetch
git merge origin/staging
```

## Deploy Drupal

```
docker exec -it nfa_fmis_php composer install
docker exec -it nfa_fmis_php ./vendor/bin/drush deploy
```

## Only if needed, reload the containers

```
cd /data/sites/fmi-docker
docker compose down && docker compose up -d
```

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
mc ls nfa/nfa-backup/nfa01.nfa.go.ug/farmers
```
* Choose the backup you want and download it, for example
```
mc cp nfa/nfa-backup/nfa01.nfa.go.ug/farmers/backup-2023-01-26T03-00-00.tar.gz .
```
* Extract the backup files to a backup directory:
```
tar xvf backup-2023-01-26T03-00-00.tar.gz
```
* The backup doesn't contain a sql file that can be used to import the db into drupal. To generate a sql file run
```
docker run --rm --name nfa_backup_db -v [absolute-path-to-backup]/db-data:/var/lib/mysql -d mariadb:10.10 
(docker exec -i nfa_backup_db mysqldump -u drupal -pdrupal drupal) > db.sql
docker rm -f nfa_backup_db
```
You can now import the database to drupal using your favourite method, for example
```
ddev import-db < db.sql
```
