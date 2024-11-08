 2022年08月08日投稿

# cutコマンド
***ファイルなどから行ごとに一部の文字を切り取るコマンド***です。
下はよく使うオプションです。

|オプション|　意味|
|--|--|
|-c|取り出す文字の位置を指定して取り出す|
|-f|取り出すフィールド番号を指定する|
|-d|デリミタ（区切り文字)を指定|

オプションなどの資料です。

https://atmarkit.itmedia.co.jp/ait/articles/1610/31/news026.html

いろいろオプションを使って行きます。

#### ●-c
１行目から4文字目を取り出します。
```
% echo "ABCDEF" | cut -c 1-4
ABCD
```
echoに```-e```を入れてみます。nを入れてみると下のように出力できます。
```
% echo -e "ABCDEFGH\n12345678" | cut -c 3-7 
CDEFG
34567
```
このような書き方もできます。
```
 % echo -e "ABCDEFGHI\nabcdefgh\n12345678" | cut -c "3,5,7"
CEG
ceg
357
```

他のオプションも試してみてください。

cutコマンドは各行から1行を切り出します。以下がオプションです。

![スクリーンショット 2022-07-19 12.53.24.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/b49a9ef8-2488-1f0e-2514-6ded9013a3be.png)

> 引用　　https://webkaru.net/linux/cut-command/

上のオプションをベースに実行して