This page lists the checks that should be run to validate the deployment of the core services

| order | service | context | test | command |
| ----- | ------- | ------- | ---- | ------- |
  1     |elasticsearch | single mode | cluster health should be yellow | curl -sf elasticsearch:9200/_cluster/health?wait_for_status=yellow&timeout=15s
  1     |              | cluster mode | cluster health should be green | curl -sf elasticsearch:9200/_cluster/health?wait_for_status=green&timeout=30s
  2     |etcd | * | endpoint health | etcdctl --endpoints "http://etcd:2379" endpoint health \| grep -qw healthy
  3     |nats | * | |
  4     |ampbeat | | 
  5     |kibana | |
  6     |prometheus | |
  7     |alertmanager | |
  8     |node_exporter | |
  9     |nats_exporter | |
  10    |haproxy_exporter | |
  11    |grafana | |
  12    |proxy | |
  13    |amplifier | |
  14    |gateway | |
  15    |agent | |
  16    |portal | |