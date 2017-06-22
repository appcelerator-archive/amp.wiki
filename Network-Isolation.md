Cf. issue #1305

Network isolation should be implemented to restrict access to core services.
Identifying the services that should talk together will help building the list of networks and which services should use them.

| Network name | Usage | Main service | Other services |
| ------------ | ----- | ------------ | -------------- |
| public       | for services that should be able to be routed by the proxy | haproxy | kibana, grafana, prometheus, amplifier-gateway, portal |
| logs | log gathering and processing chain | elasticsearch | kibana, ampbeat, amplifier |
| queue | message processing | nats | agent, ampbeat, amplifier |
| storage | kv store | etcd | amplifier |
| core | api server | amplifier | amplifier-gateway |
| monitoring | metrics gathering and processing | prometheus | grafana, alertmanager, node_exporter, nats_exporter, haproxy_exporter, elasticsearch, etcd, amplifier, amplifier-gateway, agent |