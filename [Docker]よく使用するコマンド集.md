- 起動中コンテナ確認

`docker ps`

- コンテナ一覧確認

`docker ps -a`

- イメージ確認

`docker images`

- コンテナにログイン(コンテナ起動中)

`docker exec <サービス名> -it bin/bash`

- コンテナ削除

`docker rm <コンテナID>`

- イメージ削除

`docker rmi <イメージID>`

- コンテナ確認

`docker-compose ps`

- イメージ作成

`docker-compose build`

- コンテナ起動

`docker-compose up`

- コンテナ停止

`docker-compose stop`

- コンテナ停止＆削除

`docker-compose down`