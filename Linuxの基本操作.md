https://www.kagoya.jp/howto/it-glossary/develop/wsl2_linux/

コマンド

```
pwd
ls
ls -la
su -
exit
ps
ls --help
ls bin
ls boot
cd cdrom
mount/unmount
cd dev
cd etc
ls home
ls lib
ls media
ls mnt
ls opt
ls proc
cd root
ls run
ls sbin
cd srv
ls sys
cd usr
cd var
net
ls net*
history
vi ~/.bash_history
history
!117(プロセス番号のこと)
！１２３
vi usb_mpodeswitch.conf
vi updatedb.conf
Ctrl + a/e

# 変数
INU="pochi.txt"
echo $INU
echo "$INU"
echo '$INU'
unset INU

# 環境変数
env
env | more
INU="pochi.txt"
export INU
env
env | grep INU

```

⚫︎絶対パス
ルートディレクトリからのパスを全て入力

```
/usr/local/bin/***

```

⚫︎相対パス

```
#ファイル操作
ls -a　　　すべて表示
ls -l 　　ファイル詳細
ls -la
ls -i
ls -li

```

https://eng-entrance.com/linux_command_ls

```
mkdir pressure
rmdir pressure

mkdir env/pressure
mkdir -p env/pressure
ls env
mkdir -p env/pressure

```

●ファイルのコピーddコマンド

```
dd if=/dev/zero of=zero.dat bs=512 count=1024

レクチャーではサイズゼロのファイルをコピーしているが、　実際のデータを使用する場合は、
以下のようにcdromデバイスからデータを読み取って、isoイメージファイルを生成したりするのに使う。

dd if=/dev/cdrom of=install.iso

```

⚫︎ファイルのコピー移動削除

```
vi hello.c
cp hello.c hello.3c
cp hello2.c hello.3c
ls hello*
rm hello3.c

mkdir sourcecode
cp hello.c sourcecode/
ls  sourcecode/
cp hello.c sourcecode/hello3.c
ls  sourcecode/
ls -la  sourcecode/
mv hello2.c sourcecode/
ls  sourcecode/
mv sourcecode/hello2.c/
ls  sourcecode/

rm -fR sourcecode

```

⚫︎find ファイル検索コマンド

```
cd /etc
find ./
find .-name networks
sudo find. -name networks  (ctrl + aで先頭に移動)

```

⚫︎圧縮アーカイブ tarコマンド

```
cd work2
cd ../
ls work2
tar czf work2.tar.gz work2
ls -l
mv work2.tar.gz tempdata/
tar xvzf work2.tar.gz

```

⚫︎圧縮アーカイブ gzip、bzip2コマンド

```
tar cf test3. test3.txt
ls -l
tar xf test3.tar
tar rf test3.tar test2.txt.org
ls -l
cp test3.tar ../tempdata/
ls -la
cd ../tempdata
tar xf test3.tar

cd../
cd work2
gzip test3.txt
mv test3.txt.gz ../tempdata
cd ../tempdata
rm test3.txt
gzip -vd test3.txt.gz (展開して置換)
cd ../work2
tar xvzf  test3.tar
bzip2 -v test3.txt
ls -l
bzip -d test3.txt.bz2
ls -la

```

⚫︎圧縮アーカイブ xz、cpioコマンド

```
cd work2
xz test3.txt
ls -l
xz -d test3.txt.xz

CPIO
*copy-out/insert/copy-pass mode
ls > filelist.txt(リダイレクト)
vi filelist.txt
cpio -o < filelist.txt > files.cpio(-oはcopy out)
ls -l
ls | cpio -o > files2.cpio
ls -l
ls ..
mv files.cpio ../tempdata/
cd ../tempdata
mkdir files
mv files.cpio files/
cpio -i <files.cpio
mkdir copyto
cpo -pd copyto <filelist.txt
ls -l
ls copyto

```

⚫︎ リンク
ファイルに別の名前でアクセスする仕組み

```
・ハードリンク
ファイルに別の名前(iノードに異なる名前)

・シンボリックリンク
ファイルに別の名前(iノードに番号を持たず、別名のみ管理)

●ファイルシステム
ディスク上で「ファイルを管理する仕組み」
VFS(virtual file system)
異なるデバイスに統一的にアクセスするための仕組み
全てのデバイスをファイルとして使える

```

```
cd work2
ls test3.txt sample.txt
ls *.txt
ls -li *.txt
rm test3.txt
cat sample.txt
ln -s sample.txt sample2.txt
ls -li
ls -li *.txt
rm sample.txt
ls -li *.txt
cat sample2.txt

```

!https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/ec43e95a-3e96-5dcd-2677-b18303d3a05a.png

⚫︎ストリーム

cutコマンド

```
mkdir work3
cp/etc/passwd ./
vi passwd
:$
:0
cut -d: -f1,6 passwd
cut -d: -f1,6 passwd > homedir.txt
ls -l
vi homedir

```

!https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/5406795e-e66d-2e74-ad9c-37f57a4619ea.png

!https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/78312a92-95d0-a01e-528b-861ae632627f.png

⚫︎プロセスの制御 psコマンド

```
$ ssh -l ユーザー名　サーバー名
$ ps
$ ps au
$ ps auxf
$ ps l
$ top(qで抜ける)

```

⚫︎コマンドログ

```
$ uptime
$ free
$ ps aux
$ mkdir work2
$ cd work2
$ vi sample.txt
$ ssh -l ユーザー名　サーバー名
$ ps ax
$ kill -9 5207 (vimのプロセス番号)
$ vi sample.txt
$ ps ax |grep vim
$ kill -SIGKILL5245

tail sample.txt
bg PID
jobs

```

⚫︎コマンド番外編

```
Animal % touch -d '2022-07-08' pochi

Animal % mkdir -p wanko1/pochi
hashimotonoriaki@MacBook-Pro-3 Animal % ls
		elephant		monkey
Zoo.tar			gorillas			practice.txt
dog				wanko1
hashimotonoriaki@MacBook-Pro-3 Animal % cd wanko1
hashimotonoriaki@MacBook-Pro-3 wanko1 % ls
pochi
hashimotonoriaki@MacBook-Pro-3 wanko1 %

```

```
sudo chown root:root test.txt
ls -la test.txt
sudo vi test.txt

chmod o+w test.txt
sudo chmod o+w test.txt

```

隠しファイル作成

```
$ touch .ファイル名

```

### 絶対パスと相対パス

- ***パス*** ファイルやフォルダの場所
- ***絶対パス*** どんな場所から実行しても特定の場所を表す情報
- ***相対パス*** 今いる場所を基準にした、特定の場所を表す情報

```
gcc コマンド
ldd コマンド
ldconfigコマンド
crontab -e

```

```
mkdir -p

$ touch -t 20220712 file1
$ ls -l
$ cp -p file1 file2  #同じ時間で合わせる
$ cp -i とかだと上書きしますか。みたいに聞かれます。
$ cp -r

chownはファイルの所有ユーザー、所有グループ変更、 chgrpは所有グループ変更

配下の全てのディレクトリ、ファイルの設定をし、-Rオプションが必要です。
所有グループに書き込み権限を付与するにはg+w

umaskはデフォルトのアクセス権を設定するコマンド。

chmod 774 ファイル名　　　　　所有グループへの権限が7 これは　読み取り4 +書き込み2+実行1の権限が付与される。
ファイルの所有グループに、書き込み権と実行権を与えるコマンド

SUIDが設定された実行ファイルはファイルの所有者の権限で実行。SUIDを付与するにはchmod u+sを実行

rmdir は空のディレクトリを削除するコマンド　-rをつけるとディレクトリを削除

```

### psコマンド集

https://www.udemy.com/course/5dayslinux/

https://www.udemy.com/course/linuxlpic/