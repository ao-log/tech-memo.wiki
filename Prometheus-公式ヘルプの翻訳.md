# Introduction

### Overview

https://prometheus.io/docs/introduction/overview/

Prometheus は SoundCloud 社によって開発されたオープンソースのモニタリング、アラームツールキットです。
2012 年に開始してから、Prometheus は多くの企業、組織に採用され、プロジェクトは多くの活動的な開発者、コミュニティからなっています。

...

##### Features

* メトリック名とキーバリューのペアによって同定される、時系列データの、多次元データモデル。
* 次元を活用するフレキシブルなクエリ言語
* 分散ストレージではない。1 台のサーバ。
* 時系列データは HTTP を通して pull することで得られる。
* 時系列データの push も intermediary gateway によりサポートされる。
* ターゲットは、サービスディスカバり、もしくは静的な設定により加えられる。
* 複数のグラフ描画、ダッシュボードモデルのサポート

##### Components

Prometheus のエコシステムは複数のコンポーネントから構成される。多くは公式である。

* Prometheus server。データを取得し、時系列データを蓄積。
* アプリコードを実装するためのクライアントライブラリ
* push gateway。短命ジョブ用。
* HAProxy, StatsD, Graphite などのサービスに特化した exporter
* alertmanager。アラートをハンドリングするためのもの。
* various support tools

##### アーキテクチャ

https://prometheus.io/assets/architecture.svg

##### When does it fit?

時系列データを記録するのに有用。動的なサービス志向アーキテクチャのモニタリングに適している。マイクロサービスの世界では、多次元データコレクションとクエリは強みである。

Prometheus は信頼性に重きを置いてデザインされている。例えば、停止中にすぐ問題に気づけるように。Prometheus server はスタンドアローンで、ネットワークストレージ、他のリモートサービスに依存しない。インフラの他の部分が壊れても、Prometheus 部分は信用できる。セットアップするために、高価なインフラも不要である。

##### When does it not fit?

Prometheus は信頼性に価値を置いています。障害中でもシステムの統計情報を見ることができます。100%の精度を求めるのであれば、例えば課金。Prometheus は良い選択ではありません。収集されtデータが詳細で十分でないためです。課金用のデータ分析は他のシステムを使うのが適していて、Prometheus は残りのモニタリングを担うのが最良です。
