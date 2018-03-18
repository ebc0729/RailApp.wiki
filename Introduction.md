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
### トラブルシューティング
上記コマンドを叩いて何がエラーが発生した場合、  
[トラブルシューティングページ](./troubles/index)を見てみましょう。  
前に同じようなエラーに遭遇した人がいるかもしれません。