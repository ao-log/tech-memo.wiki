# インストール時に注意したこと

Windows とのデュアルブートにした。

* Windows の高速ブートを無効化。
* DVD を焼き、UEFI の DVD からブートし、インストールする。(Legacy の　DVD からではない。)

# インストール後

### 名前解決

下記ファイルを編集し、8.8.8.8 を追加。

* /etc/resolv.conf
* /etc/resolvconf/resolv.conf.d/base

### パッケージアップデート

```
$ sudo apt update
$ sudo apt upgrade
```

### 日本語入力

```
$ sudo apt install fcitx-mozc
```

### Google Chrome

```
$ sudo apt install google-chrome-stable 
```

### LibraOffice

https://ja.libreoffice.org/

### atom

markdown-preview はデフォルトで入っている。

```
$ sudo add-apt-repository ppa:webupd8team/atom
$ sudo apt-get update
$ sudo apt-get install atom
```

### Docker

```
$ sudo apt install docker-compose
$ sudo usermod -aG docker ユーザ名
```

### Ansible

```
$ sudo apt install ansible
```

### WireShark

```
$ sudo apt install wireshark
```

### ファイルサーバ(samba)へのアクセス

```
$ apt install cifs-utils
$ mount.cifs //XX.XX.XX.XXX/Share /mnt/ -o username=ユーザ名
```
