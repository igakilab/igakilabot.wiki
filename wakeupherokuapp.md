``` sh
#!/bin/sh

# パラメータの設定
wakeup_time=7
sleep_time=1
log_file=~/wakeupherokuapp.log

# 関数の定義
check_wakeup_hour()
{
  if [ $wakeup_time -le $sleep_time ] ; then
    if [ $1 -ge $wakeup_time ] && [ $1 -lt $sleep_time ]
      then return 0 ; fi
  else
    if [ $1 -ge $wakeup_time ] || [ $1 -lt $sleep_time ]
      then return 0 ; fi
  fi
  return 1
}

# メイン
echo "---------------------" >> $log_file
echo "----- WAKEUPHEROKUAPP (" `date` ")" >> $log_file

if check_wakeup_hour `date "+%-H"` ; then
  echo "----- send http request" >> $log_file
  # ここにhttp送信コマンドを書く
  wget "http://testbot-igakilab.herokuapp.com/" 1>> $log_file 2>&1
fi
```