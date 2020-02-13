# Railsプロジェクトの作成

- Rails version: 6.0.2.1
- Ruby version: ruby 2.6.5

## 導入フロー

- Rubyのバージョンが`2.6.5`でインストールするとエラーが出るため、`2.5.5`で`$ rails _6.0.2_ new TwiApp`を行う
- インストール後、`rbenv local 2.6.5`と`Gemfile`の書き換えをし、`$ bundle install`するとうまくいきました

https://github.com/BoxPistols/tweetApp_Rails_TP/commit/21b486f41e94a865864776f28dc226ab2f30cf83

![image](https://user-images.githubusercontent.com/10333049/73958404-3ba0f300-494b-11ea-9afd-00e1772c8930.png)


関連記事
- rails install
https://qiita.com/TAByasu/items/47c6cfbeeafad39eda07#bundlerのインストール

- Mysqlで新規作成
https://qiita.com/reeenapi/items/9fc38c4f2f8186c78288

---

## Cloneで作成

環境設定
https://qiita.com/kamillle/items/5a7befd0ebad47378832

- 2.5.5で入れてから2.6.5だとうまくいく
- gem install / gem update
- bundle install

DB作成
https://techacademy.jp/magazine/7207

- rake db:create
- 一旦 2.5.5でないとbundleもうまくいかなかった

