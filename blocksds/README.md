# blocksds dcoker image
NDS(Nitendo DS)の新しい開発環境である [blocksds](https://blocksds.skylyrac.net/) を使用して、NDSの開発環境を整える。 \
Docker Hub にイメージが公開されているのでそれをベースに開発環境と構築する。

## ビルド
### 初回・Dockerfile 変更時（ビルドして起動）
```bash
docker compose up -d --build
```

※もし自分のユーザー ID が 1000 以外（id -u で確認）の場合は、以下のように実行してください。

```bash
UID=$(id -u) GID=$(id -g) docker compose up -d --build
```

### コンテナに入って作業する
```bash
docker compose exec app bash
```

2回目以降の起動（Dockerfile を変えていないとき）は以下でも可能です。

```bash
docker compose up -d
```

### 作業終了後の停止
```bash
docker compose down
```

### スクリプトで実行
#### ビルド
```bash
docker-blocksds.sh make -j4
```

#### 実行
```bash
docker-blocksds.sh <実行ファイル名>
```

## サンプルをclone
```bash
git clone https://codeberg.org/blocksds/sdk.git
cd sdk/examples
```

