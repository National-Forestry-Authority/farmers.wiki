# How to deploy to treefarm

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

## Access the production server with the deploy user
```
ssh deploy@154.72.199.254
```

## Refresh the codebase

```
cd /data/sites/fmi-docker/src-nfa-fmis
git fetch
git merge origin/master
```

## Deploy Drupal

```
docker exec -it nfa_fmis_php composer install
docker exec -it nfa_fmis_php ./vendor/bin/drush deploy
```

## Only if needed, reload the containers

```
cd /data/sites/fmi-docker
docker-compose down && docker-compose up -d
```

## Backup the database
To make a db backup

```
docker exec -it nfa_fmis_php ./vendor/bin/drush sql:dump | gzip > "$(date +"%Y%m%d").sql.gz"
```
