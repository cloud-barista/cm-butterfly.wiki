# Quick Start by source code base

## Source code clone from github repository
```shell
git clone https://github.com/cloud-barista/cm-butterfly.git
```

## Environment variable setup
```shell
cd cm-butterfly
cp conf/setup.sample.env conf/setup.env
```
### edit setup.env if you need (default is localhost)
> -> CICADA_URL\
> -> HONEYBEE_URL\
> -> BEETLE_URL\

```shell
source conf/setup.env
```

## start server 
```shell
go run main.go
```