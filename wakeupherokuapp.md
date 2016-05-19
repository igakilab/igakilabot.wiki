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
  wget "http://igakilabot.herokuapp.com/" 1>> $log_file 2>%1
fi
```