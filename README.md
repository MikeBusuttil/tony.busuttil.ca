Papa's website

## Pull updates

```sh
git pull
wget -O compose.yml https://raw.githubusercontent.com/MikeBusuttil/tony.busuttil.ca/master/compose.yml
```

## Server setup

```sh
cd /var/apps/tbag
docker compose -f ./tbag.yml down
mv www old-www
git init
git remote add origin https://github.com/MikeBusuttil/tony.busuttil.ca.git
git sparse-checkout set --no-cone /www/
git fetch --depth 1 --filter=blob:none origin master
git checkout -b master --track origin/master
docker compose up -d
```
