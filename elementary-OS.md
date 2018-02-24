# インストール時に注意したこと

Windows とのデュアルブートにした。
DVD を焼き、UEFI の DVD からブートし、インストールする。(Legacy の　DVD からではない。)

# インストール後

### 名前解決

下記ファイルを編集し、8.8.8.8 を追加。

* /etc/resolv.conf
* /etc/resolvconf/resolv.conf.d/base

### パッケージアップデート

```
apt-get update
apt-get upgrade
```

### 日本語入力

```
apt-get install fcitx-mozc
```

