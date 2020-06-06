## Functions 

サーバーを建てなくても、常時リクエストに答えてくれる環境を作るための便利なもの。  

## 立ち上げる簡単なサンプル

* https://cloud.google.com/functions/docs/tutorials/http#functions-change-directory-python

## プロジェクトの削除方法

* https://qiita.com/sekitaka_1214/items/e11287b78adf3f468d7f
* 何かサンプル作る時は、プロジェクトごと分けて使うと、プロジェクトごと消滅させられるので楽

## インスタンスをプロジェクト間で移動する方法

* https://qiita.com/k_myoda/items/e5aeea4e73f436fca87f

## gcloud のコマンドあれこれ

### デフォルトのプロジェクト設定

`gcloud config set project ${project-id}`

### function の deploy

`gcloud functions deploy ${function_name} --runtime python37 --trigger-http --allow-unauthenticated`

## API で instance を起動・停止する

* `POST https://compute.googleapis.com/compute/v1/projects/myproject/zones/zone/instances/example-instance/stop`
* `POST https://compute.googleapis.com/compute/v1/projects/myproject/zones/zone/instances/example-instance/start`

を使って、  

* myproject
* zone
* example-instance

に相当する部分を書き換えればいい

* 情報は、functions なら環境変数に埋めればいいかな？

* 参考: https://cloud.google.com/compute/docs/instances/stop-start-instance?hl=ja#api_1

