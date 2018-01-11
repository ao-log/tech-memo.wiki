[[Linux]]

# 環境

RHEL7

# 概要

systemd ではシステムの起動を「Unit」によって実施する。「Unit」には様々なタイプがあるが、管理者が主に設定するのは「service」タイプのUnitとなる。

|拡張子|説明|
|---|---|
|service|サービス|
|target|複数のUnitをグループ化（ランレベルの単位）|

# ターゲット

いわば、ランレベル。

|ランレベル|target|説明|
|---|---|---|
|0|poweroff.target|システム停止|
|1|rescue.target|シングルユーザーモード|
|2,3,4|multi-user.target|マルチユーザーモード|
|5|graphical.target|GUIモード|
|6|reboot.target|システム再起動|
|-|emergency.target|緊急モード|

システムのデフォルトは、multi-user.target もしくは graphical.target とする。表示方法、変更方法は下記の通り。

|コマンド|説明|
|---|---|
|systemctl get-default|デフォルトターゲットの表示|
|systemctl set-default|デフォルトターゲットの変更|

システムのシャットダウンは systemctl を使って行うこともできる。target を変更するという発想になっている。

|コマンド|説明|
|---|---|
|systemctl poweroff|シャットダウンして電源を切る（ログインしているユーザに通知も送る）|
|systemctl reboot|再起動|

# ターゲットごとの Unit

OS を起動した時に、どのサービスを起動するかに関心がある場合がほとんど。サービスを enable にすると該当 target の下にシンボリックリンクが作成される仕組み。disable にするとリンクが削除される。

```
$ ls /etc/systemd/system/multi-user.target.wants/
NetworkManager.service  google-accounts-daemon.service       google-startup-scripts.service    rsyslog.service
acpid.service           google-clock-skew-daemon.service     ntpd.service                      sshd.service
auditd.service          google-instance-setup.service        postfix.service                   tuned.service
chronyd.service         google-ip-forwarding-daemon.service  prometheus-node_exporter.service  yum-cron.service
crond.service           google-network-setup.service         prometheus.service
expand-root.service     google-shutdown-scripts.service      remote-fs.target
```

# systemctl

・サービス一覧

|コマンド|説明|
|---|---|
|systemctl list-units --type service|サービスの一覧（ロード済み）|
|systemctl list-unit-files --type service|サービスの一覧|

・個々のサービス（自動起動）

|コマンド|説明|
|---|---|
|systemctl enable サービス名|サービスの自動起動有効化|
|systemctl disable サービス名|サービスの自動起動無効化|
|systemctl is-active サービス名|サービスが実行中かどうか|
|systemctl is-enabled サービス名|サービスの自動起動が有効になっているかどうか|

・個々のサービス（サービス稼動）

|コマンド|説明|
|---|---|
|systemctl status サービス名|サービスの稼動状況確認|
|systemctl start サービス名|サービス開始|
|systemctl stop サービス名|サービス停止|
|systemctl restart サービス名|サービスの再起動|
|systemctl daemon-reload|設定の再読み込み|

# 自作サービス

## ユニットファイルの場所とファイル名

Unit の定義ファイルは下記表の場所にある。

|パス|説明|
|---|---|
|/usr/lib/systemd/system|パッケージで配布されたUnitファイルの配置場所|
|/etc/systemd/system|主にユーザ作成のUnit置き場。上記ディレクトリよりも優先される|

```unit_name.type_extension```

サービスなので、unit_name.service となる。

既存サービスのファイルを確認するには下記コマンドを実行する。

```
systemctl cat サービス名
```

## ユニットファイルの構造

```
[Unit]　ユニットのタイプに依存しない汎用的なオプションが含まれます。
[unit type]　たとえば、サービスユニットファイルには [Service] セクションが含まれます。
[Install] — systemctl enable および disable コマンドで使用されるインストールについての情報が含まれます。
```

### [Unit]

|オプション|説明|
|---|---|
|Description|ユニットの分かりやすい説明です。このテキストは、たとえば systemctl status コマンドの出力に表示されます。|
|After|ユニットが開始される順序を定義します。ユニットは、After で指定されたユニットがアクティブにされた後にのみ開始されます。|

### [Service]

|オプション|説明|
|---|---|
|Type|ExecStart および関連オプションの機能に影響を与えるユニットプロセスの起動タイプを設定します。simple がデフォルト値で、ExecStart で起動するプロセスはサービスのメインプロセスです。|
|ExecStart|ユニットの起動時に実行されるコマンドまたはスクリプトを指定します。|
|ExecStop|ユニットの停止時に実行されるコマンドまたはスクリプトを指定。|
|ExecReload|ユニットの再読み込み時に実行されるコマンドまたはスクリプトを指定。|
|Restart|このオプションが有効にされた状態で、サービスは systemctl コマンドによる完全な停止の例外と共に、そのプロセスの終了後に再起動します。|
|PIDFile|pid ファイル|

### [Install]

|オプション|説明|
|---|---|
|WantedBy|該当ユニットに弱く依存するユニットの一覧です。このユニットが有効な場合、WantedBy に一覧表示されるユニットは、このユニットについての Want 依存関係を取得|


# 参考

[RHEL:第9章 SYSTEMD によるサービス管理](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/system_administrators_guide/chap-managing_services_with_systemd)

[RHEL:9.6. システムのユニットファイルの作成および変更](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/system_administrators_guide/sect-managing_services_with_systemd-unit_files)

[めもめも：Systemd入門(4) - serviceタイプUnitの設定ファイル](http://enakai00.hatenablog.com/entry/20130917/1379374797)

[Qiita:Systemd メモ書き](https://qiita.com/a_yasui/items/f2d8b57aa616e523ede4)

[Qiita:Systemdを使ってさくっと自作コマンドをサービス化してみる](https://qiita.com/DQNEO/items/0b5d0bc5d3cf407cb7ff)

[書籍:プロのためのLinuxシステム構築・運用技術](https://www.amazon.co.jp/%E3%83%97%E3%83%AD%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE-Linux%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E6%A7%8B%E7%AF%89%E3%83%BB%E9%81%8B%E7%94%A8%E6%8A%80%E8%A1%93-Software-Design-plus/dp/4774145017)