# Dockerで○○したい

## `8080port` で接続できるwebコンテナを立てたい

コマンド : `docker run -d -p 8080:80 httpd`

`docker run` は imageを指定してコンテナを起動できます  
`-d` はバックグラウンドでプロセスを動かします (これをつけないとコマンドプロンプトを占有し続けます)  
`-p 8080:80` はコンテナに接続するポート番号とコンテナが受信するポート番号を指定できます (コンテナに8080portで接続要求すると80portで接続されます)  
`httpd` は `docker run` で立ち上げるコンテナのImageファイルを指定します (参考 : imageファイルってなに？)

<details>

<summary> 実行例 </summary>

```bash
$ docker run -d -p 8080:80 httpd
Unable to find image 'httpd:latest' locally
latest: Pulling from library/httpd
52d2b7f179e3: Pull complete
5bfaffbad7bf: Pull complete
460cd5c32012: Pull complete
ba29f61f6139: Pull complete
92baf798eff7: Pull complete
Digest: sha256:333f7bca9fb72248f301fd2ae4892b86d36cc2fdf4c6aa49a6700f27c8e06daf
Status: Downloaded newer image for httpd:latest
6ca00299f64ae903e80df9531bf9cbeda3aa2ead5618c09438aa91b3f8af42e5
```

**ログの説明**  
`Unable to find image 'httpd:latest' locally` は `docker run` を実行した環境に imageファイル `httpd:latest` が存在しないことを記載しています  
`latest: Pulling from library/httpd` は `library/httpd` から `httpd` の(ログではimage名が省略されています) `latest` 版をダウンロード(pull)する旨が記載されてあります  
上記をかみ砕くと `httpd` イメージの最新版(latest)をダウンロード(pull)する旨が記載されています  

```text
52d2b7f179e3: Pull complete
5bfaffbad7bf: Pull complete
460cd5c32012: Pull complete
ba29f61f6139: Pull complete
92baf798eff7: Pull complete
```  

download状況を記載しています  

```bash
Digest: sha256:333f7bca9fb72248f301fd2ae4892b86d36cc2fdf4c6aa49a6700f27c8e06daf
Status: Downloaded newer image for httpd:latest
```

`digest` は ダウンロードされたimageの固有識別値です  
`Status` は Download結果を表示しています  
`6ca00299f64ae903e80df9531bf9cbeda3aa2ead5618c09438aa91b3f8af42e5` 起動されたコンテナのIDです  

</details>

## コンテナ(サーバ)が起動しているか確認したい

コマンド : `docker ps`

起動しているコンテナのリストが表示されます

<details>

<summary> 実行例 </summary>

```bash
$ docker ps
CONTAINER ID   IMAGE     COMMAND              CREATED         STATUS         PORTS                  NAMES
6ca00299f64a   httpd     "httpd-foreground"   8 minutes ago   Up 8 minutes   0.0.0.0:8080->80/tcp   amazing_elion
```

CONTAINER IDに記載されているIDは全体のIDの一部です。以下に本当のIDを記載します  
`6ca00299f64ae903e80df9531bf9cbeda3aa2ead5618c09438aa91b3f8af42e5`

</details>

## Dockerコンテナの `/usr/local/apache2/htdocs/` に ホスト からindex.htmlをコピーしたい

コマンド : `docker cp index.html <DockerコンテナID>:/usr/local/apache2/htdocs/`

ホスト環境(Dockerを動かしているサーバ)からコンテナの指定ディレクトリにファイルをコピーします  
同名のファイルが既に存在する場合上書きされます

<details>

<summary> 実行例 </summary>

```bash
$ docker cp index.html 6ca00299f64a:/usr/local/apache2/htdocs/
Successfully copied 3.07kB to 6ca00299f64a:/usr/local/apache2/htdocs/
```

`Successfully copied 3.07kB` のファイルがコピーに成功したことが記載されてあります  
`to 6ca00299f64a:/usr/local/apache2/htdocs/` コンテナIDと指定したディレクトリに対して実行されたことが記載されてあります

</details>
