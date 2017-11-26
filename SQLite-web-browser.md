# Dockerfile

```
FROM armhf/alpine

RUN apk update && \
    apk add python curl && \
    curl -sSL https://bootstrap.pypa.io/get-pip.py | python

RUN pip install sqlite-web
```

