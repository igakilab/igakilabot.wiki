windowsでhubotを生成した時の手順をここに示します。
- [node.jsのインストール](##node.jsのインストール)
- [パッケージの準備](##パッケージの準備)
- [hubotの生成](##hubotの生成)
- [hubotの動作確認](##hubotの動作確認)


## node.jsのインストール

 https://nodejs.org/ にアクセスし、最新版のnode.jsのインストーラをダウンロードします。  
 インストーラを実行し、node.jsをインストールします。  
node.jsはよくバージョンアップをするので、windows用のパッケージマネージャーを利用する方法もあります。


## パッケージの準備

これ以降の作業はコマンドプロンプト上で行います。  
http://lab.aratana.jp/entry/2014/12/04/185053 を参考に作業を進めました。  
必要なパッケージをnpmコマンドを使って、インストールしていきます。

yeomanのインストール  
```
> npm install -g yo
```
hubotのインストール
```
> npm install -g hubot
```
hubotジェネレータのインストール
```
> npm install -g generator-hubot
```
slackアダプタのインストール
```
> npm install -g hubot-slack
```
その他のパッケージのインストール
```
> npm install -g coffee-script
> npm install -g grunt-cli
> npm install -g bower
```

## hubotの生成

パッケージをひととおりインストールしたら、早速hubotを生成します。  
hubotを生成したいフォルダを作成していない場合は作成します。
```
> mkdir test-bot
```
hubotを生成したいフォルダに移動します。
```
> cd test-bot
```
hubotを生成しましょう。  
下記のコマンドを入力し、generator-hubotを起動させます。
```
> yo hubot
```

ジェネレータが起動すれば、各質問に答えていきます。  
`Bot adapter`の項目には`slack`と入力します。

もしエラーが発生してうまくいかない場合は、コマンドラインですべて指定する方法があります。  
この方法を使用するとうまくいく場合があります。
```
> yo hubot --owner="User" --name="test-bot" --description="my first bot" --adapter=slack
```

## hubotの動作確認

正常に生成できたら、hubotを生成したディレクトリで下記コマンドを入力し、hubotを起動させてみます。
```
> bin\hubot.cmd
```

文字が出力されます。  
入力待ち状態になれば、下記を入力します
```
test-bot> test-bot ping
```
`PONG`と返答が帰ってくれば成功になります。