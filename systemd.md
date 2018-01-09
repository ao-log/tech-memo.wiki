[[Linux]]

# systemctl

・サービス一覧、自動起動

|コマンド|説明|
|---|---|
|systemctl list-units --type service|サービスの一覧（ロード済み）|
|systemctl list-unit-files --type service|サービスの一覧|
|systemctl enable サービス名|サービスの自動起動有効化|
|systemctl disable サービス名|サービスの自動起動無効化|

・個々のサービス

|コマンド|説明|
|---|---|
|systemctl is-active サービス名|サービスが実行中かどうか|
|systemctl is-enabled サービス名|サービスの自動起動が有効になっているかどうか|
|systemctl status サービス名|サービスの稼動状況確認|
|systemctl start サービス名|サービス開始|
|systemctl stop サービス名|サービス停止|
|systemctl restart サービス名|サービスの再起動|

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




# 参考

https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/system_administrators_guide/chap-managing_services_with_systemd