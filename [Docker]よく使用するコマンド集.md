# Docker

- 起動中コンテナ確認

`docker ps`

- コンテナ一覧確認

`docker ps -a`

- イメージ確認

`docker images`

- コンテナのイメージダウンロード~起動

`docker run --name <コンテナ名> <イメージ名>:<タグ名>　<コンテナ起動直後のコマンド>`

- コンテナ起動

`docker start <コンテナID>`

- コンテナ停止

`docker stop <コンテナID>`

- コンテナにログイン(コンテナ起動中)

`docker exec <サービス名> -it bin/bash`

- コンテナ削除

`docker rm <コンテナID>`

- イメージ削除

`docker rmi <イメージID>`

# docker-compose

- コンテナ確認

`docker-compose ps`

`docker-compose ps -a`

- イメージ作成

`docker-compose build`

- コンテナ起動

`docker-compose up`

- コンテナ停止

`docker-compose stop`

- コンテナ停止＆削除

`docker-compose down`