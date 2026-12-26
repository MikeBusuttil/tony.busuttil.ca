# Papa's website

## Pull updates

```sh
git pull
wget -O compose.yml https://raw.githubusercontent.com/MikeBusuttil/tony.busuttil.ca/master/compose.yml
```

## Serve locally

```sh
python3 -m http.server 8000 -b 0.0.0.0 -d www
```

## Server setup

```sh
cd /var/apps/tbag
docker compose -f ./tbag.yml down
mv www old-www
git init
git remote add origin https://github.com/MikeBusuttil/tony.busuttil.ca.git
git sparse-checkout set --no-cone /www/
git config core.repositoryformatversion 1
git config extensions.partialClone origin
git fetch --depth 1 --filter=blob:none origin master
git checkout -b master --track origin/master
wget -O compose.yml https://raw.githubusercontent.com/MikeBusuttil/tony.busuttil.ca/master/compose.yml
docker compose up -d
```
