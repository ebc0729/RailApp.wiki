# RailApp 開発ルール

## git について
### ブランチの作り方
開発のブランチ(featureブランチ)を作って各々開発します。
```
$ git checkout master
$ git pull origin master
$ git branch feature/xxx
$ git checkout feature/xxx
```

### プルリクエスト
```
$ git add .
$ git commit -m "メッセージ"
$ git push origin feature/xxx
```

そしてgithubに移動し、プルリクエストを行う。Asigneeは自分以外のプロジェクトの人
