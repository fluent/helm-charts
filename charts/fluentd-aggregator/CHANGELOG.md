# Fluentd Aggregator Helm Chart Changelog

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

## [v1.3.0] - 2026-12-20

### Added

- Add `topologySharding` to create a `StatefulSet`, `HorizontalPodAutoscaler` and `PodDisruptionBudget` per topology domain behind the shared `Service`. ([#775](https://github.com/fluent/helm-charts/issues/775)) @ranyhb

## [v1.2.1] - 2026-12-18

### Changed

- Update _Fluentd Aggregator_ OCI image to [v2.3.1](https://github.com/fluent/fluentd-aggregator-docker-image/releases/tag/v2.3.1) (_Fluentd_ [v1.20.1](https://github.com/fluent/fluentd/releases/tag/v1.20.1)). ([#782](https://github.com/fluent/helm-charts/pull/782)) @stevehipwell

## [v1.2.0] - 2026-11-18

### Changed

- Update _Fluentd Aggregator_ OCI image to [v2.3.0](https://github.com/fluent/fluentd-aggregator-docker-image/releases/tag/v2.3.0) (_Fluentd_ [v1.20.1](https://github.com/fluent/fluentd/releases/tag/v1.20.1)). ([#772](https://github.com/fluent/helm-charts/pull/772)) @stevehipwell

## [v1.1.0] - 2026-10-07

### Changed

- Update _Fluentd Aggregator_ OCI image to [v2.2.0](https://github.com/fluent/fluentd-aggregator-docker-image/releases/tag/v2.2.0) (_Fluentd_ [v1.19.4](https://github.com/fluent/fluentd/releases/tag/v1.19.4)). ([#760](https://github.com/fluent/helm-charts/pull/760)) @stevehipwell
- Make `ServiceMonitor` path configurable via `serviceMonitor.endpointConfig.path`. ([#760](https://github.com/fluent/helm-charts/pull/760)) @stevehipwell

## [v1.0.0] - 2026-07-15

### Changed

- Update _Fluentd Aggregator_ OCI image to [v2.1.0](https://github.com/fluent/fluentd-aggregator-docker-image/releases/tag/v2.1.0) (_Fluentd_ [v1.19.3](https://github.com/fluent/fluentd/releases/tag/v1.19.3)). ([#739](https://github.com/fluent/helm-charts/pull/739)) @stevehipwell

## [v1.0.0-beta.1] - 2026-06-07

### Added

- Added initial release. ([#737](https://github.com/fluent/helm-charts/pull/737)) @stevehipwell

<!--
RELEASE LINKS
-->
[UNRELEASED]: https://github.com/fluent/helm-charts/tree/main/charts/fluentd-aggregator
[v1.3.0]: https://github.com/fluent/helm-charts/releases/tag/fluentd-aggregator-1.3.0
[v1.2.1]: https://github.com/fluent/helm-charts/releases/tag/fluentd-aggregator-1.2.1
[v1.2.0]: https://github.com/fluent/helm-charts/releases/tag/fluentd-aggregator-1.2.0
[v1.1.0]: https://github.com/fluent/helm-charts/releases/tag/fluentd-aggregator-1.1.0
[v1.0.0]: https://github.com/fluent/helm-charts/releases/tag/fluentd-aggregator-1.0.0
[v1.0.0-beta.1]: https://github.com/fluent/helm-charts/releases/tag/fluentd-aggregator-1.0.0-beta.1
