# Exporters SIG Charter

## Purpose

Prometheus succeeds when users can collect useful metrics from the systems they operate. Exporters make infrastructure, hardware, and software observable by collecting data from those systems and exposing it as Prometheus metrics.

The Exporters SIG grows and sustains this ecosystem. It brings together contributors, maintainers, and people with domain expertise to expand exporter coverage, share knowledge, and keep exporters evolving alongside Prometheus.

## Scope

The SIG grows the exporter ecosystem within the Prometheus project and the wider community. It brings in new contributors and maintainers and helps people develop the skills to build and maintain exporters.

The SIG sets shared technical direction for exporters and their supporting libraries and tools. It coordinates work across exporters and guides maintainers on how to use new Prometheus features.

The SIG reviews incoming exporter donations and assesses whether Prometheus should accept them as official exporters. It guides exporters through their maturity lifecycle and helps them meet the production standards expected of Prometheus exporters.

### Exclusions

Irrelevant for this SIG

## Repositories and responsibilities

The SIG covers all exporters and their supporting repositories in the `prometheus` and `prometheus-community` organizations. Repository maintainers retain responsibility for strategy, policy, and implementation in their repositories.

The initial exporter repositories are:

* [prometheus/blackbox_exporter](https://github.com/prometheus/blackbox_exporter)
* [prometheus/cloudwatch_exporter](https://github.com/prometheus/cloudwatch_exporter)
* [prometheus/collectd_exporter](https://github.com/prometheus/collectd_exporter)
* [prometheus/consul_exporter](https://github.com/prometheus/consul_exporter)
* [prometheus/graphite_exporter](https://github.com/prometheus/graphite_exporter)
* [prometheus/influxdb_exporter](https://github.com/prometheus/influxdb_exporter)
* [prometheus/jmx_exporter](https://github.com/prometheus/jmx_exporter)
* [prometheus/memcached_exporter](https://github.com/prometheus/memcached_exporter)
* [prometheus/mysqld_exporter](https://github.com/prometheus/mysqld_exporter)
* [prometheus/node_exporter](https://github.com/prometheus/node_exporter)
* [prometheus/snmp_exporter](https://github.com/prometheus/snmp_exporter)
* [prometheus/statsd_exporter](https://github.com/prometheus/statsd_exporter)
* [prometheus-community/bind_exporter](https://github.com/prometheus-community/bind_exporter)
* [prometheus-community/ecs_exporter](https://github.com/prometheus-community/ecs_exporter)
* [prometheus-community/elasticsearch_exporter](https://github.com/prometheus-community/elasticsearch_exporter)
* [prometheus-community/fortigate_exporter](https://github.com/prometheus-community/fortigate_exporter)
* [prometheus-community/ipmi_exporter](https://github.com/prometheus-community/ipmi_exporter)
* [prometheus-community/json_exporter](https://github.com/prometheus-community/json_exporter)
* [prometheus-community/pgbouncer_exporter](https://github.com/prometheus-community/pgbouncer_exporter)
* [prometheus-community/postgres_exporter](https://github.com/prometheus-community/postgres_exporter)
* [prometheus-community/rsyslog_exporter](https://github.com/prometheus-community/rsyslog_exporter)
* [prometheus-community/smartctl_exporter](https://github.com/prometheus-community/smartctl_exporter)
* [prometheus-community/stackdriver_exporter](https://github.com/prometheus-community/stackdriver_exporter)
* [prometheus-community/systemd_exporter](https://github.com/prometheus-community/systemd_exporter)
* [prometheus-community/windows_exporter](https://github.com/prometheus-community/windows_exporter)
* [prometheus-community/yet-another-cloudwatch-exporter](https://github.com/prometheus-community/yet-another-cloudwatch-exporter)

Supporting repositories are:

* [prometheus/exporter-toolkit](https://github.com/prometheus/exporter-toolkit): shared tooling for building exporters.
* [prometheus/procfs](https://github.com/prometheus/procfs): access to system, kernel, and process metrics.
* [prometheus-community/node-exporter-textfile-collector-scripts](https://github.com/prometheus-community/node-exporter-textfile-collector-scripts): scripts for the node exporter textfile collector.
* [prometheus-community/pro-bing](https://github.com/prometheus-community/pro-bing): a library for building continuous probers.
* [prometheus-community/snmp](https://github.com/prometheus-community/snmp): tools and configurations for translating SNMP into Prometheus metrics.

The archived repositories [prometheus/haproxy_exporter](https://github.com/prometheus/haproxy_exporter), [prometheus/host_exporter](https://github.com/prometheus/host_exporter), and [prometheus/snmp_exporter_mibs](https://github.com/prometheus/snmp_exporter_mibs) also fall within this area.

## Leads

| Name | GitHub username | Affiliation |
| ---- | --------------- | -------- |
| Arthur Sens | [@ArthurSens](https://github.com/ArthurSens) | Grafana Labs |
| Ben Kochie | [@SuperQ](https://github.com/SuperQ) | Independent |
| Joe Adams | [@sysadmind](https://github.com/sysadmind) | WebstaurantStore |

## Public communication channels

* **Slack:** [#prometheus-exporters-dev](https://cloud-native.slack.com/archives/C08CJ0A471D) on CNCF Slack.
* **Meetings:** Every other Friday at 16:00 UTC. [Join the meeting](https://meet.google.com/neo-oeig-aha) · [Prometheus public calendar](https://calendar.google.com/calendar/u/0/embed?src=prometheus.io_bdf9qgm081nrd0fe32g3olsld0%40group.calendar.google.com).
* **Agenda and notes:** [Exporter working group notes](https://docs.google.com/document/d/1Te8zOAHaY_g5BHrishj416cYaVrWlQxrBVMAl-zAor4/edit).
