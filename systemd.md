[[Linux]]

# 環境

RHEL7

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

・ターゲット

|コマンド|説明|
|---|---|
|systemctl get-default|デフォルトターゲットの表示|
|systemctl set-default|デフォルトターゲットの変更|

他にもレスキューモードに入ることもできるみたい。

・システムのシャットダウン

|コマンド|説明|
|---|---|
|systemctl poweroff|シャットダウンして電源を切る（ログインしているユーザに通知も送る）|
|systemctl reboot|再起動|
|shutdown --halt +m|マシンの電源を切らずにシャットダウン。一定の遅延後(m分後)にシャットダウン|

# 自作サービス

## ユニットファイルの場所とファイル名

/etc/systemd/system/ ディレクトリーは、システム管理者が作成するか、またはカスタマイズするユニットファイル用に予約されます。ユニットファイル名は以下のフォーマットを使用します。
```unit_name.type_extension```
サービスなので、unit_name.service になります。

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

### systemctl
[RHEL:第9章 SYSTEMD によるサービス管理](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/system_administrators_guide/chap-managing_services_with_systemd)

[RHEL:9.6. システムのユニットファイルの作成および変更](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/system_administrators_guide/sect-managing_services_with_systemd-unit_files)

[めもめも：Systemd入門(4) - serviceタイプUnitの設定ファイル](http://enakai00.hatenablog.com/entry/20130917/1379374797)

[Qiita:Systemd メモ書き](https://qiita.com/a_yasui/items/f2d8b57aa616e523ede4)

[Qiita:Systemdを使ってさくっと自作コマンドをサービス化してみる](https://qiita.com/DQNEO/items/0b5d0bc5d3cf407cb7ff)