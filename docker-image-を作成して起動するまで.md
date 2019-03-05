## docker image の作成

```bash
$ docker build -t typescript-nuxtjs .
```

## docker image の起動

```bash
$ docker run -d -p 3333:3333 typescript-nuxtjs
```
## docker process の CONTAINER ID を取得

```bash
$ docker ps
```

## docker コンテナを停止

```bash
$ docker stop CONTAINER ID
```
