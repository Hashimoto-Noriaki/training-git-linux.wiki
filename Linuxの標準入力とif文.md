

標準出力`read`は入力された値を変数に格納します。

```
$ cat input.sh
read name
echo "${name}"
$　chmod 755 input.sh
$ ./input.sh
Taro
Taro

```

### readのオプションを

readには4つオプションがあります。

●`read -s`***画面に入力内容が表示されなく***なります。

●`read -p (-sp)`***標準入力の前に文字列を表示***します。

●`read -a`***画面に入力した内容を表示***します。

```
$ cat input.sh
read name

echo "${name}"

read -p "入力:" message
echo  "${message}"

read -sp "パスワード:" password

echo "${password}"

#配列
read -a fruitss
echo "${sports[@]}"　　#@は全選択

$ ./09_01_standard_input.sh
Taro
Taro
入力:こんにちは
こんにちは
パスワード:12345678
apple

```

# 引数

```
$ cat 09_02_arguments.sh
#!/bin/bash

# 第0引数(実行ファイル)
echo "${0}"

#第1引数
echo "${1}"
$ chmod 755 arguments.sh
$ ./09_02_arguments.sh
./09_02_arguments.sh

$ ./09_02_arguments.sh ABC
./09_02_arguments.sh
ABC

$ cat 09_02_arguments.sh
#!/bin/bash

# 第0引数(実行ファイル)
echo "${0}"

#第1引数
echo "${1}"

echo "第2引数: ${2}"

echo "第3引数: ${3}"

#引数の数
echo "引数の数: ${#}"

# 全引数
echo "全引数:${@}"

$ ./09_02_arguments.sh 1 2 3 4 5 a b c d
./09_02_arguments.sh
1
第2引数: 2
第3引数: 3
引数の数: 9
全引数:1 2 3 4 5 a b c d

```

# if文

Linux のif文では3通りの書き方があります。

●if　test条件文

```
if [条件式1]; then
  #条件式1を満たす場合　　分岐処理1
elif [条件式2]; then
  #条件式1を満たさず条件式2を満たす場合　分岐処理2
else;
  #条件式1を満たさない場合、条件式2を満たさない場合      分岐処理3
fi

```

実際に使っていきます。

```
$ cat if.sh
name="${1}"
age="${2}"

if test "${name}" == "Ichiro";then
        echo "私はイチロー"
elif test "${name}" != "Mary";then
        echo "メアリーではない"
else
        echo "メアリーです"
fi

$ ./if.sh
メアリーではない
$ ./if.sh Ichiro
私はイチロー
$ ./if.sh yuko
メアリーではない
$ ./if.sh Mary　30
メアリーです

```

nameだけではなくageも使ってみました。

```
$ cat if.sh
name="${1}"
age="${2}"

if test "${age}" -ge 100; then
        echo "100以上"
elif test "${age}" -gt 40; then
        echo "41~99"
else
        echo "40以下"
fi

if test "${name}" == "Ichiro"; then
        echo "私はイチロー"
elif test "${name}" != "Mary"; then
        echo "メアリーではない"
else
        echo "メアリーです"
fi

$ chmod 755 if.sh
$ ./if.sh Ichiro 65
41~99
私はイチロー
noriaki@PC-AIR-00259:~/day09$ ./if.sh Mary 65
41~99
メアリーです
noriaki@PC-AIR-00259:~/day09$ ./if.sh Mary 123
100以上
メアリーです
noriaki@PC-AIR-00259:~/day09$ ./if.sh Yuko 23
40以下
メアリーではない

```

これらの記事に条件式の詳細が載っています。

http://itdoc.hitachi.co.jp/manuals/3020/30203S3530/JPAS0134.HTM

https://www.pasonatech.co.jp/workstyle/column/detail.html?p=7450

https://www.sejuku.net/blog/53707

# if文の別の使い方

上と同じ文でtestを削除して`[]`をつけます。

```
$ cat if2.sh
name="${1}"
age="${2}"

if [ "${age}" -ge 100 ]; then
        echo "100以上"
elif [ "${age}" -gt 40 ]; then
        echo "41~99"
else
        echo "40以下"
fi

if  [ "${name}" == "Ichiro" ]; then
        echo "私はイチロー"
elif [ "${name}" != "Mary" ]; then
        echo "メアリーではない"
else
        echo "メアリーです"
fi

$ ./if2.sh Ichiro 55
41~99
私はイチロー
$ ./if2.sh Mary 123
100以上
メアリーです
$ ./if2.sh Ann 23
40以下
メアリーではない

```

***使い道が多い***のが`[[]]`です。

```
$ cat if3.sh
name="${1}"
age="${2}"

if [[ "${age}" -ge 100 ]]; then
        echo "100以上"
elif [[ "${age}" -gt 40 ]]; then
        echo "41~99"
else
        echo "40以下"
fi

if  [[ "${name}" == "Ichiro" ]]; then
        echo "私はイチロー"
elif [[ "${name}" != "Mary" ]]; then
        echo "メアリーではない"
else
        echo "メアリーです"
fi

$ ./if3.sh Mary 110
100以上
メアリーです
$ ./if3.sh Mary 110
100以上
メアリーです
$ ./if3.sh Yuko 10
40以下
メアリーではない

```

# (())を使ったif文

((条件式))と記述し、>,<などの比較式を使うことができます。

```
$ cat if3.sh
name="${1}"
age="${2}"

if (( "${age}" >= 100 )); then
        echo "100以上"
elif (( "${age}" > 40 )); then
        echo "41~99"
else
        echo "40以下"
fi

if  [[ "${name}" == "Ichiro" ]]; then
        echo "私はイチロー"
elif [[ "${name}" != "Mary" ]]; then
        echo "メアリーではない"
else
        echo "メアリーです"
fi

$ ./if3.sh Mary 56
41~99
メアリーです
$ ./if3.sh Ann 17
40以下
メアリーではない
$ ./if3.sh Ann 17
40以下
メアリーではない

```

# 計算式を書いてif文実行

```
$ cat if3.sh
number=12
if (( "${number}" + 20 == 32 )); then
        echo "32"
fi

num=21
(( num++ ))
echo "${num}"

count=30
(( count+=3))
echo "${count}"

$ ./09_06_if.sh
32
22
33

$ num=100
$ (( num++ ))
$ echo $num
101
$ (( num++ ))
$ echo $num
102
$ (( num-- ))
$ echo $num
101
$ (( num-- ))
$ echo $num
100
$ (( num*=5 ))
$ echo $num
500
$ (( num/=100 ))
$ echo $num
5
$ (( num%=2 ))
$ echo $num
1

```

# if文の否定形

if文の否定形の書き方です。条件の処理を満たさない場合の処理を記述します。

1. if !test 条件式; then
2. if [!条件式]; then
3. if [[!条件式]]; then
4. if !(( 条件式　)); then

```
$ cat if_not.sh
day=$(date '+%d')
echo $day #今日は17日

if ! test "${day}" -eq 10; then
        echo "今日は10日ではないです"
fi

$ chmod 755 if_not.sh
$ ./if_not.sh
17
今日は10日ではないです

$ cat if_not.sh
day=$(date '+%d')
echo $day #今日の日付は17日

if ! test "${day}" -eq 17; then
        echo "今日は10日ではないです"
fi

if [ ! "${day}" -eq 15 ]; then
        echo "[]のif文実行"
fi

if [[ ! "${day}" -eq 15 ]]; then
        echo "[[]]のif文実行"
fi

$ ./if_not.sh
17
[]のif文実行
[[]]のif文実行

$ cat if_not.sh

day=$(date '+%d')
echo $day #今日は17日

if ! test "${day}" -eq 17; then
        echo "今日は10日ではないです"
fi

if [ ! "${day}" -eq 15 ]; then
        echo "[]のif文実行"
fi

if [[ ! "${day}" -eq 15 ]]; then
        echo "[[]]のif文実行"
fi

# $# 引数の数
if ! (( "${#}" ==  0 )); then
        echo "引数が存在"
fi

$ ./if_not.sh ABCD
17
[]のif文実行
[[]]のif文実行
引数が存在

```

# ifのOR

A or Bみたいに複数の条件のどれかを満たせば実行されるif文です。

1. if test 条件式1 || test 条件式2; then
2. if [条件式1] || [条件式2]; then
3. if [条件式1 -o 条件式2]; then
4. if [[条件式1 || 条件式2]]; then
5. if ((条件式1 || 条件式2)); then

```
$ cat if_or.sh
color="${1}"
echo "${color}"

#test
if test "${color}" == "White" || test "${color}" == "Black";then
        echo "飼っていた猫の色はWhite,Blackです"
fi

$ chmod 755 if_or.sh
$ ./if_or.sh White
White
飼っていた猫の色はWhite or Blackです

```

別の書き方

```
$ cat if_or.sh
color="${1}"
echo "${color}"

#test
if test "${color}" == "White" || test "${color}" == "Black";then
        echo "飼っていた猫の色はWhite or Blackです"
fi

if [ "${color}" == "White" ] || [ "${color}" == "Gray" ];then
        echo "飼っていた猫の色はWhite or Grayです"
fi

$ ./if_or.sh Gray
Gray
飼っていた猫の色はWhite or Grayです

```

別の使い方で`[]`を使います。

```
$ cat if_or.sh
color="${1}"
echo "${color}"

#test
if test "${color}" == "White" || test "${color}" == "Black";then
        echo "飼っていた猫の色はWhite or Blackです"
fi

if [ "${color}" == "White" -o  "${color}" == "Gray" ];then
        echo "飼っていた猫の色はWhite or Grayです"
fi

$ ./if_or.sh Gray
Gray
飼っていた猫の色はWhite or Grayです

```

別の使い方で`[[]]`を使います。

```
$ cat if_or.sh
color="${1}"
echo "${color}"

if [[ "${color}" == "White" || "${color}" == "Orange" ]];then
        echo "飼っていた猫の色はWhite or Orangeです"
fi

$ ./if_or.sh White
White
飼っていた猫の色はWhite or Orangeです

```

別の使い方で`(())`を使います。

```
year=$(date "+%Y")
#2022
if (( "${year}" > 2000 || "${year}" <= 2100 ));then
        echo "21世紀です"
fi
$ ./if_or.sh
21世紀です

```

# AND

A AND Bみたいに複数の条件の全てを満たせば実行されるif文です。

1. if test 条件式1 && test 条件式2; then
2. if [条件式1] && [条件式2]; then
3. if [条件式1 -a 条件式2]; then
4. if [[条件式1 && 条件式2]]; then
5. if ((条件式1 && 条件式2)); then

```
$ cat if_and.sh
name="${1}"
age="${2}"

if test "${name}" == "Ichiro" && test "${age}" -gt 20;then
        echo "nameがIchiroかつ20より大きい"
fi

$ chmod 755 if_and.sh
$ ./if_and.sh Ichiro 30
nameがIchiroかつ20より大きい

```

別の使い方で`[]`を使います。

```
$ cat if_and.sh
name="${1}"
age="${2}"

if  [ "${name}" == "Ichiro" ] && [ "${age}" -gt 20 ];then
      echo "nameがIchiroかつ20より大きい"
fi
$ ./if_and.sh Ichiro 35
nameがIchiroかつ20より大きい

$ cat if_and.sh
name="${1}"
age="${2}"

if  [ "${name}" == "Ichiro" -a "${age}" -gt 20 ];then
      echo "nameがIchiroかつ20より大きい"
fi
$ ./if_and.sh Ichiro 40
nameがIchiroかつ20より大きい

```

別の使い方で`[[]]`を使います。

```
$ cat if_and.sh
name="${1}"
age="${2}"

if  [[ "${name}" == "Ichiro" && "${age}" -gt 20 ]];then
      echo "nameがIchiroかつ20より大きい"
fi

$ ./if_and.sh Ichiro 25
nameがIchiroかつ20より大きい

```

dateなどを使って閏年か判定します。

```
$ cat if_and.sh
name="${1}"
age="${2}"

#if test "${name}" == "Ichiro" && test "${age}" -gt 20;then
if  [[ "${name}" == "Ichiro" && "${age}" -gt 20 ]];then
      echo "nameがIchiroかつ20より大きい"
fi

year=$( date "+%Y" )
#2022
year=2004
# 4で割り切れて、100でわりきれない
if (( "${year}" % 4 == 0 && "${year}" % 100 != 0 ));then
        echo "うるう年"
fi

$ ./if_and.sh Ichiro 25
nameがIchiroかつ20より大きい
うるう年
```

```
$ cat if_and.sh
name="${1}"
age="${2}"

#if test "${name}" == "Ichiro" && test "${age}" -gt 20;then
if  [[ "${name}" == "Ichiro" && "${age}" -gt 20 ]];then
      echo "nameがIchiroかつ20より大きい"
fi

year=$( date "+%Y" )
#2022
year=2000 #2000年に変更
# 4で割り切れて、100でわりきれない
if (( "${year}" % 4 == 0 && "${year}" % 100 != 0 ));then
        echo "うるう年"
fi

$ ./if_and.sh Ichiro 25
nameがIchiroかつ20より大きい
```
```
$ cat if_and.sh
name="${1}"
age="${2}"

#if test "${name}" == "Ichiro" && test "${age}" -gt 20;then
if  [[ "${name}" == "Ichiro" && "${age}" -gt 20 ]];then
      echo "nameがIchiroかつ20より大きい"
fi
```

```
year=$( date "+%Y" )
#2022
year=2000
# 4で割り切れて、100でわりきれない
if (( "${year}" % 4 == 0 && "${year}" % 100 != 0 ));then
        echo "うるう年"
else
        echo "うるう年ではない"
fi

$ ./if_and.sh Ichiro 25
nameがIchiroかつ20より大きい
うるう年ではない
```
```
$ cat if_and.sh
name="${1}"
age="${2}"

#if test "${name}" == "Ichiro" && test "${age}" -gt 20;then
if  [[ "${name}" == "Ichiro" && "${age}" -gt 20 ]];then
      echo "nameがIchiroかつ20より大きい"
fi

year=$( date "+%Y" )
#2022
year=2000
# 400で割り切れて、100でわりきれない
if (( "${year}" % 400 == 0 || "${year}" % 4 == 0 && "${year}" % 100 != 0 ));then
        echo "うるう年"
else
        echo "うるう年ではない"
fi

$ ./if_and.sh Ichiro 25
nameがIchiroかつ20より大きい
うるう年
```



