  herokuのFree Dyno(無料プラン)ではしばらくアプリにアクセスがないと、勝手にスリープ状態になってしまいます。herokuの無料プランにある制限は以下の通りです。
- 30分間アプリにアクセスがないとスリープ状態になる
- 直近24時間のうち、18時間以上アプリを起動状態にはできない

これらの問題を解決するために以下の方法があります
- heroku-keepaliveパッケージを使い、定期的にアプリにアクセスを行う
- アドオンのschedulerを使い、指定した時間にアプリを起動させる(問題あり)

参考url
- http://qiita.com/tenten0213/items/06935e62ea363f75b4f3
- http://blog.spacemarket.com/code/hubot-on-heroku-free-dyno/

## heroku-keepaliveを設定する
 
hubotに定期的(デフォルトで5分)にアクセスするheroku-keepaliveを設定します。  
herokuにデプロイするhubotのモジュールにheroku-keepaliveパッケージを追加する必要がありますが、
デフォルトで入っています。

heroku-keepaliveはherokuの環境変数を設定することで、有効にすることができます。  
以下のコマンドを実行します
```
> heroku config:add HUBOT_HEROKU_KEEPALIVE_URL=<webappのアドレス>
> heroku config:add HUBOT_HEROKU_SLEEP_TIME=<HH:MM形式>
> heroku config:add HUBOT_HEROKU_WAKEUP_TIME=<HH:MM形式>
> heroku config:add TZ=Asia/Tokyo
```

herokuのダッシュボード（webページ）からでも変更できます。
設定をしたら、念のためにwebappを再起動しておきます
```
> heroku restart
```


## schedulerを使う

herokuappの無料プランには24時間のうち6時間はアプリが停止してしまいます。
アプリが停止するとheroku-keepaliveが動作しなくなってしまいます。  
指定の時間にアプリを再起動させるためschedulerを使用します。

しかし、schedulerはherokuのアドオンであるため、scheduler自体は無料ですが、
クレジットカードの登録が必要となります。  
クレジットカードの登録をするのはいやなので、シェルスクリプトで定期的にhttpリクエストを送る方法を編み出しました。