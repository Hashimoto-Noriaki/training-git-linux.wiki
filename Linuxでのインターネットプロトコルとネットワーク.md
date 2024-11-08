2022年08月30日投稿

# Linuxでのネットワーク確認

まず下のコマンドでネットワークの中身は見れます。
```
$  less /etc/services
# 省略
tcpmux          1/tcp                           # TCP port service multiplexer
echo            7/tcp
echo            7/udp
discard         9/tcp           sink null
discard         9/udp           sink null
systat          11/tcp          users
daytime         13/tcp
daytime         13/udp
netstat         15/tcp
qotd            17/tcp          quote
chargen         19/tcp          ttytst source
chargen         19/udp          ttytst source
ftp-data        20/tcp
ftp             21/tcp
fsp             21/udp          fspd
ssh             22/tcp                          # SSH Remote Login Protocol
telnet          23/tcp
smtp            25/tcp          mail
time            37/tcp          timserver
time            37/udp          timserver
whois           43/tcp          nicname

#省略
```
これでPCのhostnameがわかります。
```
$ less /etc/hostname

PC-AIR-00259
/etc/hostname (END)
$ $ less /etc/hosts
```

### hostname
hostnameを確認していきます。
```
$ hostname
PC-AIR-00259
```
### ipコマンド
ipコマンドはルーティングを見たり追加したりするコマンドです。
```
$ ip
$ man ip
```
下のコマンドでは***ネットワークデバイスの状況を確認***できます。
```
$ ip link show
```
***IPアドレスの状況を確認***できます。
```
$ ip addr show
```
ルーティングテーブルの状況を確認します。
```
$ ip route show
```
