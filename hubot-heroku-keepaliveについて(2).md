## シェルスクリプトで定期的にhttpリクエストを送る

 sleepしてしまったherokuappを起動させるために、httpリクエストを自動的に送信するスクリプトを作りました。  
(これをraspberry piに登録して運用してみました)

### スクリプト

以下に作ったシェルスクリプトを載せておきます。  
これは1時間ごとに自動的に実行されることを想定しています。
`wakeup_time`と`sleep_time`に時間の値を設定し、指定の場所にhttp送信コマンドを書きます。

``` sh
#!/bin/sh

# パラメータの設定
wakeup_time=7
sleep_time=0
log_file=/var/log/wakeupherokuapp.log

# 関数の定義
# is_wakeup_hour <hour> <wakeup_hour> <sleep_hour>
# 起動している時間帯の時に0を返却します
is_wakeup_hour()
{
  if [ $2 -le $3 ] ; then
    if [ $1 -ge $2 ] && [ $1 -lt $3 ]
      then return 0 ; fi
  else
    if [ $1 -ge $2 ] || [ $1 -lt $3 ]
      then return 0 ; fi
  fi
  return 1
}

# メイン
echo "---------------------" >> $log_file
echo "----- WAKEUPHEROKUAPP (" `date` ")" >> $log_file

if is_wakeup_hour `date "+%-H"` $wakeup_time $sleep_time ; then
  echo "----- send http request" >> $log_file
  # ここにhttp送信コマンドを書く
  wget "http://testbot-igakilab.herokuapp.com/" 1>> $log_file 2>&1
  wget "http://igakilabot.herokuapp.com/" 1>> $log_file 2>&1
fi
```


cronを使って一時間ごとに実行するようにするとよいです。
/etc/cron.hourly/にスクリプトを保存します