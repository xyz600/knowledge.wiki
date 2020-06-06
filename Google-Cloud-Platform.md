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

### API 利用

* `POST https://compute.googleapis.com/compute/v1/projects/myproject/zones/zone/instances/example-instance/stop`
* `POST https://compute.googleapis.com/compute/v1/projects/myproject/zones/zone/instances/example-instance/start`

を使って、  

* myproject
* zone
* example-instance

に相当する部分を書き換えればいい

### python library

```python
def restartInstance(auth_http, gce_service):
  request = gce_service.instances().start(project="myproject", zone="zone", instance="example-instance")
  response = request.execute(auth_http)

      print response
```

* 情報は、functions なら環境変数に埋めればいいかな？

* 参考: https://cloud.google.com/compute/docs/instances/stop-start-instance?hl=ja#api_1

## 認証周りの情報について

* 背景
    * GCP functions で instance を立ち上げるため、↑の rest API にアクセスすれば良い
    * GCP functions が適切な認証を受ける必要があって、どの認証を受ければいいかを知りたい
* 認証を受ける方法のユースケース
    * https://cloud.google.com/docs/authentication?hl=ja#authentication_strategies
    * というわけで「GCP 環境内でサービス アカウントに代わって限定公開データにアクセスする → 環境提供のサービス アカウント」が正しそう
* 注意点
    * 上の定義によると、簡単に遊ぶ場合を考えるとローカルのテスト方法とデプロイ先のテスト方法が異なる
* 情報源：下記あたりがよさそう?
    * https://cloud.google.com/compute/docs/api/prereqs?hl=ja
    * https://cloud.google.com/compute/docs/access/create-enable-service-accounts-for-instances?hl=ja#api_1