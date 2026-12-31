# Fluent Operator CRDs (Fluentd) Helm Chart Changelog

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

### Changed

- Updated CRDs with the latest Kubernetes API schemas ([#2189](https://github.com/fluent/fluent-operator/pull/2189))

## [v4.5.0] - 2026-12-02

### Added

- Add the prometheus, prometheus_monitor and prometheus_output_monitor inputs ([#2128](https://github.com/fluent/fluent-operator/pull/2128))
- Let a catch-all filter keep its place in the filter order ([#2125](https://github.com/fluent/fluent-operator/pull/2125))
- Add ports to expose inputs the operator can't derive ports for ([#2090](https://github.com/fluent/fluent-operator/pull/2090))
- Support a PodDisruptionBudget for the Fluentd StatefulSet ([#2085](https://github.com/fluent/fluent-operator/pull/2085))

### Fixed

- Set spec.annotations on the StatefulSet and DaemonSet too ([#2119](https://github.com/fluent/fluent-operator/pull/2119))

## [v4.4.0] - 2026-10-28

### Changed

- Updated Fluentd CRD with the latest Kubernetes API schemas ([#2041](https://github.com/fluent/fluent-operator/pull/2041))

## [v4.3.0] - 2026-08-17

### Changed

- No chart changes; version aligned with fluent-operator v4.3.0 release (appVersion v3.10.0)

## [v4.2.0] - 2026-06-09

### Changed

- No chart changes; version aligned with fluent-operator v4.2.0 release (appVersion v3.9.0)

## [v4.1.0] - 2026-05-21

### Changed

- Updates to CRDs for fluent-operator v3.8.0 compatibility

## [v4.0.0] - 2026-04-19

### Changed

- Initial release of v4 chart

<!--
RELEASE LINKS
-->
[UNRELEASED]: https://github.com/fluent/helm-charts/tree/main/charts/fluent-operator-crds-fluentd
[v4.6.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-fluentd-crds-4.6.0
[v4.5.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-fluentd-crds-4.5.0
[v4.4.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-crds-fluentd-4.4.0
[v4.3.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-crds-fluentd-4.3.0
[v4.2.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-crds-fluentd-4.2.0
[v4.1.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-crds-fluentd-4.1.0
[v4.0.0]: https://github.com/fluent/helm-charts/releases/tag/fluent-operator-crds-fluentd-4.0.0
