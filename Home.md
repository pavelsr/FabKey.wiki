Welcome to the FabKey wiki!

## Running 

Running on clean Raspbian

### Docker

```
curl -sSL https://get.docker.com | sh
# execute in folder where db placed
docker run -t --name fabkey -e "FABKEY_BOT_TOKEN=441592632:AAEACcNg6CXM_As4-zg4m68WrChis547izr" -e "FABKEY_DBI=dbi:SQLite:dbname=skud.db" --privileged pavelsr/fabkey -v ${PWD}/skud.db:/fabkey/skud.db
docker exec -it fabkey ./deploy_db.pl
```

Dockerfile:

```
FROM armhf/alpine

LABEL maintainer "Pavel Serikov <pavelsr@cpan.org>"

COPY cpanfile ./

RUN apk update && \
    apk add perl perl-dev g++ make wget curl wiringpi openssl openssl-dev && \
    curl -L https://cpanmin.us | perl - App::cpanminus && \
    rm -rf /root/.cpanm/* /usr/local/share/man/* && \
    mkdir /fabkey

RUN cpanm Device::SerialPort
RUN cpanm DBI
RUN cpanm DBD::SQLite
RUN cpanm Data::Dumper
RUN cpanm JSON::MaybeXS
RUN cpanm WWW::Telegram::BotAPI
RUN cpanm Telegram::Bot::Message
RUN cpanm Telegram::BotKit::Sessions
RUN cpanm Telegram::BotKit::Keyboards

COPY . /fabkey/

CMD ["perl", "bot_embedded.pl", "daemon", "-l", "http://*:8080"]
WORKDIR /fabkey

EXPOSE 8080
```