# 開発の始め方

## リポジトリのクローンからアプリ起動まで
```
$ git clone "url"
$ cd RailApp
$ bundle install # Gemfile に記述してある gem をインストールする
$ rails db:create # テーブルを作成する
$ rails db:migrate # マイグレーション
$ rails db:seed # seedを実行
$ rails s # アプリ起動
```