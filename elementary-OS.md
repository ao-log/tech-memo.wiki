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

### Docker 環境

```
$ sudo apt-get install docker-compose
$ sudo usermod -aG docker [ユーザ名]
```

### Vagrant

Virtualbox だと VM 作成時に PC がフリーズする事象が発生。
そのため、KVM で構築する。(Virtualbox のバージョンを上げることでも解決できるらしいが)

```
$ sudo apt-get install vagrant
```
