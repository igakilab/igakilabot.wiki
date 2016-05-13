hubotをherokuへアップロードし、slackに登録します。  
(windows環境)

## herokuの登録

https://www.heroku.com/ へアクセスします。  
「Sign up」をクリックし、必要情報を入力して登録します。  
登録したメールアドレスにメールが送信され、メール内のリンクへアクセスすることで、  
パスワードを設定し、登録完了になります。


## heroku toolbeltのインストール

herokuへの登録が終了したら、toolbeltをダウンロードします。  
herokuのログイン後のダッシュボードに表示されるチュートリアルで取得するか、  
heroku内のtoolbeltダウンロードページから、インストーラをダウンロードします。  
https://toolbelt.heroku.com/ ここにアクセスしてもOKです。


## リポジトリの作成

hubotのディレクトリをgitリポジトリとし、それをherokuサーバーへプッシュすることで、herokuへのデプロイが完了します。  
hubotをリポジトリへ移動させるか、下記コマンドを実行してリポジトリを初期化します。
```
> git init
```

必要に応じて下記コマンドを実行し、hubotの構成ファイルをコミットします
```
> git add .
> git commit -m "generate hubot"
```

これらのコマンドを実行しなくても、GithubDesktopなどでリポジトリを管理することもできます。


## herokuへのアップロード(デプロイ)

まずtoolbeltを使ってherokuへログインします。下記コマンドを実行します。
```
> heroku login
```
表示に従って、メールアドレス、パスワードを入力します。

下記コマンドを使って、appを新規作成します。  
アプリケーション名は、heroku全体でユニークであることが求められます。
アドオン等の設定も行います。
```
> heroku create test-bot
> heroku addons:add redistogo:nano
```

appを作成したら、herokuへリポジトリをプッシュします。
```
> git push heroku master
```

下記コマンドを入力することで、動作確認を行います。  
ブラウザが起動し、「Cannot GET /」と表示されればOKです。
```
heroku open
```


## slack側のhubotの設定

slack側でのhubotの設定を行います。  
slackでのhubotの設定画面を開きます。  
メッセージ一覧でチーム名を選択し、「Customize Slack」を選択するなどして、
チームのホーム画面から「Configure Apps」を選択すると到達できます。（いくつか方法があります）  
Apps一覧等が表示されれば、「hubot」を選択し、hubotの設定画面を開きます。

「Add configuration」をクリックし名前等を入力します。  
hubotの詳細画面が表示されれば、「API Token」を控えておきます。  
後ほど使用します。

## herokuへの環境変数の設定

herokuへの環境変数の設定を、下記コマンドで入力します。  
[..]の部分に適切な値を当てはめて、実行します。
```
> heroku config:set HUBOT_SLACK_TOKEN=[your token] HUBOT_SLACK_TEAM=[your team] HUBOT_SLACK_BOTNAME=[your bot name]
```
`HUBOT_SLACK_TOKEN`には先ほど控えておいたhubotの「API Token」を指定します。

これでherokuへの設定は終了です。  
slackにて登録したbotがactiveになっているのを確認し、hubotのテストメッセージを送信すると、botが返事をしてくれます。