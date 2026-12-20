## Topology Sharding

Setting `topologySharding.shards` creates a `StatefulSet`, `HorizontalPodAutoscaler` and `PodDisruptionBudget` for each shard, all behind the shared `Service`, so each topology domain (e.g. zone) can scale on its own load. Each shard's pods are pinned to their domain with a `nodeSelector` on `topologySharding.key` and labelled with `app.kubernetes.io/component: <shard>`.

```yaml
topologySharding:
  key: topology.kubernetes.io/zone
  shards:
    - us-east-1a
    - us-east-1b
    - us-east-1c

service:
  trafficDistribution: PreferSameZone
```

- Pair this with `service.trafficDistribution` set to `PreferSameZone` (or `PreferClose`) so clients send traffic to the shard in their own zone.
- `replicas`, `autoscaling.minReplicas` & `autoscaling.maxReplicas` apply to each shard, so the minimum total number of pods is the minimum multiplied by the number of shards.
- Each shard is named `<fullname>-<shard>`; each shard must be a valid DNS-1123 label and the resulting name must be no longer than 52 characters.
- Don't use a `topologySpreadConstraints` entry on the same key as `topologySharding.key`; a shard only has a single domain so this will block scheduling.
- Enabling or disabling `topologySharding` replaces the existing `StatefulSet` with new ones, so plan for the old pods being removed when migrating.
- If `persistence.enabled` is `true` each shard's `PersistentVolumeClaims` will be bound to its domain.
