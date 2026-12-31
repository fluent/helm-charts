# Fluent Operator CRDs (Fluent Bit) Helm Chart Changelog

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

## [v4.5.0] - 2026-12-02

### Added

- Add the geoip2 filter ([#2147](https://github.com/fluent/fluent-operator/pull/2147))
- Add the kafka input ([#2143](https://github.com/fluent/fluent-operator/pull/2143))
- Add the prometheus_remote_write input ([#2145](https://github.com/fluent/fluent-operator/pull/2145))
- Add the type_converter filter ([#2132](https://github.com/fluent/fluent-operator/pull/2132))
- Let a ClusterFilter run after the namespaced Filters ([#2121](https://github.com/fluent/fluent-operator/pull/2121))
- Add the sysinfo filter ([#2134](https://github.com/fluent/fluent-operator/pull/2134))
- Add totalLimitSize to the forward output ([#2127](https://github.com/fluent/fluent-operator/pull/2127))
- Add serviceAccountName to run Fluent Bit as an existing ServiceAccount ([#2120](https://github.com/fluent/fluent-operator/pull/2120))
- Let a ClusterFilter name the namespace of its Lua script ConfigMap ([#2108](https://github.com/fluent/fluent-operator/pull/2108))
- Add keyNotExists to the modify filter conditions ([#2111](https://github.com/fluent/fluent-operator/pull/2111))
- Add the mkdir option to the file output ([#2097](https://github.com/fluent/fluent-operator/pull/2097))
- Add the azure_logs_ingestion output ([#2107](https://github.com/fluent/fluent-operator/pull/2107))
- Read Kafka output rdkafka properties from secrets ([#2096](https://github.com/fluent/fluent-operator/pull/2096))
- Make the namespace routing rewrite_tag key configurable ([#2088](https://github.com/fluent/fluent-operator/pull/2088))
- Add flush interval options to the log_to_metrics filter ([#2084](https://github.com/fluent/fluent-operator/pull/2084))
- Add compress option to the forward output ([#2083](https://github.com/fluent/fluent-operator/pull/2083))

### Fixed

- Render structuredMetadataKeys of the Loki output as structured_metadata_map_keys ([#2150](https://github.com/fluent/fluent-operator/pull/2150))
- Set the pod annotations on the DaemonSet too ([#2112](https://github.com/fluent/fluent-operator/pull/2112))

## [v4.4.0] - 2026-10-28

### Changed

- Updated Output CRDs with `autoExtractTimestamp` (Splunk) and `workers` (HTTP) fields ([#2063](https://github.com/fluent/fluent-operator/pull/2063), [#2076](https://github.com/fluent/fluent-operator/pull/2076))
- Updated Parser CRDs with the `timeStrict` field ([#2081](https://github.com/fluent/fluent-operator/pull/2081))
- Updated FluentBit and Collector CRDs with the latest Kubernetes API schemas ([#2041](https://github.com/fluent/fluent-operator/pull/2041))

## [v4.3.0] - 2026-08-17

### Changed

- Updated Output CRDs with `batchSize` (OpenTelemetry), `rawLogKey` (Kafka), and `totalLimitSize` (Splunk) fields ([#2015](https://github.com/fluent/fluent-operator/pull/2015), [#2000](https://github.com/fluent/fluent-operator/pull/2000), [#2009](https://github.com/fluent/fluent-operator/pull/2009))

## [v4.2.0] - 2026-06-09

### Changed

- Updated Output CRDs with `retainMetadataInForwardMode` field ([#1973](https://github.com/fluent/fluent-operator/pull/1973))
- Updated Firehose output CRDs with additional settings ([#1954](https://github.com/fluent/fluent-operator/pull/1954))

## [v4.1.0] - 2026-05-21

### Changed

- Updates to CRDs for fluent-operator v3.8.0 compatibility

## [v4.0.0] - 2026-04-19

### Changed

- Initial release of v4 chart

<!--
RELEASE LINKS
-->
[UNRELEASED]: https://github.com/fluent/helm-charts/tree/main/charts/fluent-operator-crds-fluent-bit
[v4.6.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-fluent-bit-crds-4.6.0
[v4.5.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-fluent-bit-crds-4.5.0
[v4.4.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-crds-fluent-bit-4.4.0
[v4.3.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-crds-fluent-bit-4.3.0
[v4.2.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-crds-fluent-bit-4.2.0
[v4.1.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-crds-fluent-bit-4.1.0
[v4.0.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-crds-fluent-bit-4.0.0
