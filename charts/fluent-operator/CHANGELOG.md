# Fluent Operator Helm Chart Changelog

> [!NOTE]
> All notable changes to this project will be documented in this file; the format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
### Added - For new features.
### Changed - For changes in existing functionality.
### Deprecated - For soon-to-be removed features.
### Removed - For now removed features.
### Fixed - For any bug fixes.
### Security - In case of vulnerabilities.
-->

## [UNRELEASED]

## [v4.6.0] - 2026-12-31

### Added

- Add the kmsg input plugin ([#2162](https://github.com/fluent/fluent-operator/pull/2162))
- Add the shared HTTP server settings to the HTTP-based inputs ([#2175](https://github.com/fluent/fluent-operator/pull/2175))
- Add the azure_kusto output ([#2173](https://github.com/fluent/fluent-operator/pull/2173))

### Changed

- Updated CRDs with the latest Kubernetes API schemas ([#2189](https://github.com/fluent/fluent-operator/pull/2189))
- Bumped default Fluent Bit image tag to `5.2.2` ([#2184](https://github.com/fluent/fluent-operator/pull/2184))
- Bumped fluent-operator to [v3.13.0](https://github.com/fluent/fluent-operator/releases/tag/v3.13.0), which includes security fixes

## [v4.5.0] - 2026-12-02

### Added

- Add the geoip2 filter ([#2147](https://github.com/fluent/fluent-operator/pull/2147))
- Add the kafka input ([#2143](https://github.com/fluent/fluent-operator/pull/2143))
- Add the prometheus_remote_write input ([#2145](https://github.com/fluent/fluent-operator/pull/2145))
- Add the type_converter filter ([#2132](https://github.com/fluent/fluent-operator/pull/2132))
- Add the prometheus, prometheus_monitor and prometheus_output_monitor inputs ([#2128](https://github.com/fluent/fluent-operator/pull/2128))
- Let a catch-all filter keep its place in the filter order ([#2125](https://github.com/fluent/fluent-operator/pull/2125))
- Let a ClusterFilter run after the namespaced Filters ([#2121](https://github.com/fluent/fluent-operator/pull/2121))
- Add the sysinfo filter ([#2134](https://github.com/fluent/fluent-operator/pull/2134))
- Add totalLimitSize to the forward output ([#2127](https://github.com/fluent/fluent-operator/pull/2127))
- Add serviceAccountName to run Fluent Bit as an existing ServiceAccount ([#2120](https://github.com/fluent/fluent-operator/pull/2120))
- Let a ClusterFilter name the namespace of its Lua script ConfigMap ([#2108](https://github.com/fluent/fluent-operator/pull/2108))
- Add keyNotExists to the modify filter conditions ([#2111](https://github.com/fluent/fluent-operator/pull/2111))
- Add the mkdir option to the file output ([#2097](https://github.com/fluent/fluent-operator/pull/2097))
- Add the azure_logs_ingestion output ([#2107](https://github.com/fluent/fluent-operator/pull/2107))
- Read Kafka output rdkafka properties from secrets ([#2096](https://github.com/fluent/fluent-operator/pull/2096))
- Add ports to expose inputs the operator can't derive ports for ([#2090](https://github.com/fluent/fluent-operator/pull/2090))
- Make the namespace routing rewrite_tag key configurable ([#2088](https://github.com/fluent/fluent-operator/pull/2088))
- Support a PodDisruptionBudget for the Fluentd StatefulSet ([#2085](https://github.com/fluent/fluent-operator/pull/2085))
- Add flush interval options to the log_to_metrics filter ([#2084](https://github.com/fluent/fluent-operator/pull/2084))
- Add compress option to the forward output ([#2083](https://github.com/fluent/fluent-operator/pull/2083))

### Fixed

- Render structuredMetadataKeys of the Loki output as structured_metadata_map_keys ([#2150](https://github.com/fluent/fluent-operator/pull/2150))
- Set spec.annotations on the StatefulSet and DaemonSet too ([#2119](https://github.com/fluent/fluent-operator/pull/2119))
- Honor buffer.enable in the Fluentd outputs ([#2118](https://github.com/fluent/fluent-operator/pull/2118))
- Use the buffer scope in the Fluentd OpenSearch output ([#2115](https://github.com/fluent/fluent-operator/pull/2115))
- Honor logstashFormat: false in the Fluentd ES and OpenSearch outputs ([#2114](https://github.com/fluent/fluent-operator/pull/2114))
- Honor logstashFormat: false in the Elasticsearch ClusterOutput ([#2113](https://github.com/fluent/fluent-operator/pull/2113))
- Set the pod annotations on the DaemonSet too ([#2112](https://github.com/fluent/fluent-operator/pull/2112))
- Give each instance its own ClusterRole so rbacRules aren't overwritten ([#2094](https://github.com/fluent/fluent-operator/pull/2094))

### Changed

- The operator now creates one ClusterRole per FluentBit, Collector and Fluentd instance instead of one shared ClusterRole per component. The operator ClusterRole gains `delete` on `clusterrolebindings` and access to `poddisruptionbudgets`. Rules added by hand to the old shared ClusterRoles no longer apply; move them to `spec.rbacRules`. See the [v3.12.0 upgrade notes](https://github.com/fluent/fluent-operator/releases/tag/v3.12.0) ([#2094](https://github.com/fluent/fluent-operator/pull/2094))
- `fluentbit.output.loki.httpUser` and `httpPassword` no longer default to `myuser`/`mypass`; set them explicitly if you relied on the defaults ([#2091](https://github.com/fluent/fluent-operator/pull/2091))
- Bumped default Fluent Bit image tag to `5.2.1` ([#2124](https://github.com/fluent/fluent-operator/pull/2124))
- Bumped fluent-operator to v3.12.0

## [v4.4.0] - 2026-10-28

### Added

- `excludePath` support for the Fluent Bit tail input ([#2074](https://github.com/fluent/fluent-operator/pull/2074))
- `autoExtractTimestamp` support for the Splunk Fluent Bit output ([#2063](https://github.com/fluent/fluent-operator/pull/2063))
- `workers` support for the HTTP Fluent Bit output ([#2076](https://github.com/fluent/fluent-operator/pull/2076))
- `timeStrict` support for Fluent Bit parsers ([#2081](https://github.com/fluent/fluent-operator/pull/2081))

### Changed

- Updated CRDs with the latest Kubernetes API schemas ([#2041](https://github.com/fluent/fluent-operator/pull/2041))
- Bumped default Fluent Bit image tag to `5.1.5` ([#2079](https://github.com/fluent/fluent-operator/pull/2079))
- Bumped fluent-operator to v3.11.0

## [v4.3.0] - 2026-08-17

### Added

- `batchSize` support for the OpenTelemetry Fluent Bit output ([#2015](https://github.com/fluent/fluent-operator/pull/2015))
- `rawLogKey` and raw format support for the Kafka Fluent Bit output ([#2000](https://github.com/fluent/fluent-operator/pull/2000))
- `totalLimitSize` (storage total limit) support for the Splunk Fluent Bit output ([#2009](https://github.com/fluent/fluent-operator/pull/2009))

### Changed

- `fluentbit.service` value now accepts any valid Fluent Bit `[service]` field, merged over the chart defaults ([#2010](https://github.com/fluent/fluent-operator/pull/2010))
- Bumped default Fluent Bit image tag to `5.1.0` ([#2027](https://github.com/fluent/fluent-operator/pull/2027))
- Bumped fluent-operator to v3.10.0

## [v4.2.0] - 2026-06-09

### Added

- `fluentd.forward.retainMetadataInForwardMode` value to configure metadata retention when forwarding in forward mode ([#1973](https://github.com/fluent/fluent-operator/pull/1973))
- `fluentbit.metadata.annotations` value to add custom annotations to the FluentBit resource ([#1986](https://github.com/fluent/fluent-operator/pull/1986))

### Changed

- Bumped default Fluent Bit image tag to `5.0.6` ([#1977](https://github.com/fluent/fluent-operator/pull/1977))
- Bumped fluent-operator to v3.9.0

## [v4.1.0] - 2026-05-21

### Added

- Operator deployment now includes configurable liveness and readiness probes (hitting `/healthz` and `/readyz`) ([#1956](https://github.com/fluent/fluent-operator/pull/1956))

### Changed

- Hardened default `podSecurityContext` and `securityContext` for the operator: `runAsNonRoot`, `runAsUser/Group 65532`, `readOnlyRootFilesystem`, drop `ALL` capabilities, `seccompProfile: RuntimeDefault` ([#1956](https://github.com/fluent/fluent-operator/pull/1956))
- Bumped default Fluent Bit image tag to `v5.0.5` ([#1968](https://github.com/fluent/fluent-operator/pull/1968))
- Bumped fluent-operator to v3.8.0

## [v4.0.0] - 2026-04-19

### Changed

- Initial release of v4 chart

<!--
RELEASE LINKS
-->
[UNRELEASED]: https://github.com/fluent/helm-charts/tree/main/charts/fluent-operator
[v4.6.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-4.6.0
[v4.5.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-4.5.0
[v4.4.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-4.4.0
[v4.3.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-4.3.0
[v4.2.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-4.2.0
[v4.1.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-4.1.0
[v4.0.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-4.0.0
