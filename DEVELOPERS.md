# Developing Japan GitHub Ranking

## システム概要

[日本語しか読みたくない人ための GitHub ランキング - zzzmisa's blog](https://blog.zzzmisa.com/japan-github-ranking/)

## 日次更新

[GitHub Actions](.github/workflows/japan-github-ranking.yml) が毎日 00:00 UTC に Node.js 22 で `npm start` を実行します。手動起動も同じ処理です。[start.js](start.js) は環境変数 `PARAMS` から JSON を読み、[main.js](main.js) が出力先の README とランキングの JSON を GitHub 上で更新します。

### 外部に書き込まず確認する

```sh
node --check start.js
node --check main.js
```

この確認は構文のみです。実際の更新を伴う動作確認では、想定した検証用リポジトリと GitHub App の権限を先に確認してください。

### 設定ファイル

Actions ではリポジトリのシークレット `PARAMS` を使います。ローカルで実際に更新する場合は、[設定のひな形](params.json.sample) を参考に Git 管理外の `params.json` を作成してください。認証情報はログやコミットに残さないでください。

更新先のリポジトリをあらかじめ作成し、対象の GitHub App をインストールします。更新には Contents の書き込み権限が必要です。出力先の所有者キーは既存実装の綴りどおり `output_repogitory_owner` です。

### 出力先を実際に更新する場合

```sh
npm ci
PARAMS="$(cat params.json)" npm start
```

`params.json` は自動で読み込まれません。上の例は実行するコマンドだけに環境変数を渡します。

## 旧 IBM Cloud Functions 用の設定

`package.json` の `deploy` と `deploy-prod` は旧環境用です。Node.js 16 を指定しており、現在の `engines.node`（18 以上）を満たしません。日次更新には使いません。
