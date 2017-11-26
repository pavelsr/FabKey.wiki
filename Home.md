Welcome to the FabKey wiki!

## Running 

Running on clean Raspbian

### Docker

```
curl -sSL https://get.docker.com | sh
docker run -t -e "FABKEY_BOT_TOKEN=441592632:AAEACcNg6CXM_As4-zg4m68WrChis547izr" -e "FABKEY_DBI=dbi:SQLite:dbname=skud.db" --privileged pavelsr/fabkey
```