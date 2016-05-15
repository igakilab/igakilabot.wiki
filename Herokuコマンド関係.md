- webappを指定するときに使うオプション
```
$ heroku <コマンド> --app <webapp名>
```

- herokuからリポジトリをクローン
  - 作成したrsaキーをherokuに登録
   ```
   $ heroku keys:add
   ```
  - リポジトリをクローン
   ```
   $ git clone git@heroku.com:<webapp名>.git -o heroku
   ```