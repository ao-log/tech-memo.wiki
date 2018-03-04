# Ubuntu 系の場合

node-exporter も入る。

```
# apt install prometheus
```

##### grafana

```
# apt install grafana
```

admin:admin でログイン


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

