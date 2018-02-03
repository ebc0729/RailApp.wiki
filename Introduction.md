# 開発の始め方

## リポジトリのクローンからアプリ起動まで
```
$ git clone "url"
$ cd RailApp
$ bundle install --path vendor/bundler # Gemfile に記述してある gem をインストールする
$ npm install # npm をインストールする必要あり
$ rails db:create # テーブルを作成する
$ rails db:migrate # マイグレーション
$ rails db:seed # seedを実行
$ rails s # アプリ起動
```
