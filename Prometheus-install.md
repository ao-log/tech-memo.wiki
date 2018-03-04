# Docker の場合

### Docker Compose

```
$ cat docker-compose.yaml 
version: '2'

services:
  prometheus:
    image: prom/prometheus
    ports:
      - 9090:9090
    volumes:
      - ./etc/prometheus.yml:/etc/prometheus/prometheus.yml

  node-exporter:
    image: prom/node-exporter
    ports:
      - 9100:9100

  grafana:
    image: grafana/grafana
    ports:
      - 3000:3000
```

### Grafana

##### ログイン

admin:admin でログインする。

##### パスワード変更

[Configration] → [Server Admin]

##### データソース

[Configration] → [Data Sources]

##### Dashboard

ここから探す。
https://grafana.com/dashboards

395番 Docker Host & Container Overview
https://grafana.com/dashboards/395
22 番 Node exporter single server
https://grafana.com/dashboards/22

[Create] → [Import]
Grafana.com Dashboard に 395 を入力。
prometheus に先ほど設定したデータソースを指定。

同じ作業を 22 でも行う。

[参考:Prometheus + cAdvisor + GrafanaでDockerコンテナごとのリソースを可視化する](http://poyo.hatenablog.jp/entry/2017/03/01/010310)

TODO: cAdvisor について調査

# Ubuntu 系の場合

node-exporter も入る。

```
# apt install prometheus
```

# RHEL 系の場合

## Prometheus Server

### インストーラの入手

バイナリ版を使用。
https://prometheus.io/download/

### インストール

[参考](https://prometheus.io/docs/introduction/first_steps/)

```shell
$ tar zxvf ~/prometheus-2.0.0.linux-amd64.tar.gz
$ cd prometheus-*
```

### サービス起動

```
$ ./prometheus --config.file=prometheus.yml 
```

## exporter

バイナリ版を使用
https://prometheus.io/download/#node_exporter

### サービス起動

```
$ ./node_exporter
```

# 監視対象に加える

prometheus.yml に監視対象を記述する。

```yaml
  - job_name: node
    static_configs:
      - targets: ['localhost:9100']
```

