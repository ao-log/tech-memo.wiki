# インストール時に注意したこと

Windows とのデュアルブートにした。
Windows の高速ブートを無効化。
DVD を焼き、UEFI の DVD からブートし、インストールする。(Legacy の　DVD からではない。)

# インストール後

### 名前解決

下記ファイルを編集し、8.8.8.8 を追加。

* /etc/resolv.conf
* /etc/resolvconf/resolv.conf.d/base

### パッケージアップデート

```
$ sudo apt-get update
$ sudo apt-get upgrade
```

### 日本語入力

```
$ sudo apt-get install fcitx-mozc
```

### Google Chrome

```
$ sudo apt-get install google-chrome-stable 
```

### LibraOffice

```
$ sudo apt-get install software-properties-common
$ sudo add-apt-repository ppa:libreoffice/libreoffice-6-0 
$ sudo apt update
$ sudo apt upgrade
```

### Docker 環境

```
$ sudo apt-get install docker-compose
$ sudo usermod -aG docker [ユーザ名]
```

### Vagrant

```
$ sudo apt-get install virtualbox
$ sudo apt-get install vagrant
```
