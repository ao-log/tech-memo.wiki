[[Prometheus]]

# グループ化

https://prometheus.io/docs/prometheus/latest/configuration/configuration/#<static_config>

任意の名前のラベルをつけられる。role、service, stage などが分かりやすいか。

```yaml
  - job_name: node
    static_configs:
      - targets: ['localhost:9100']
        labels:
          group: 'web'

      - targets: ['instance-2:9100']
        labels:
          group: 'db'
```

node_memory_Active{group="web"}
