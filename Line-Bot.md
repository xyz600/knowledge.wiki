# Line Bot の作り方(GCP functions)

* 基本的な流れ
    1. line bot 用のアカウントを作る
    2. GCP Functions に bot のソースコードを deploy する
    3. できた endpoint を line bot のオプションに登録する
* gcloud functions deploy してもいいけど、最初は手で deploy した方がよさそう
    * どのようなオプションが設定可能かが全然わからんかった
    * https://cloud.google.com/sdk/gcloud/reference/functions/deploy?hl=ja
* 設定したほうが良さそうなもの
    * requiments.txt 
        * flask とか line-bot を pip で入れるためには書く必要がある
    * 環境変数
        * ソースコードを push した場所に入れるわけにも入れないと思うので
        * ソースコード側は、 `os.environ.get` とかで取る

# bot に group へ参加してもらう

* デフォルトだと、group へ招待しても参加してくれない
* 以下の説明の通り、設定を on にするだけで、呼んだら勝手に参加してくれる
    * https://developers.line.biz/ja/docs/messaging-api/group-chats/#add-bot-group-room
# 参考

* https://alpacat.hatenablog.com/entry/linebot-gcf
* https://qiita.com/spre55/items/da2ded18ac4652abb936