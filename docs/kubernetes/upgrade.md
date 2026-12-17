# Upgrading the Operator

This page covers how to upgrade pgEdge's distribution of the CloudNativePG™
operator and your PostgreSQL clusters.

## Upgrade Process Overview

Upgrading CloudNativePG involves two steps:

1. **Operator upgrade**: Update the controller deployment to the new version.
2. **Instance manager upgrade**: The operator automatically updates the instance
   manager in each PostgreSQL pod.

## Before You Upgrade

!!! warning "Review Release Notes"

    Always review the
    [CloudNativePG release notes](https://docs.pgedge.com/cloudnativepg/v1-30/release_notes/) before
    upgrading. Some versions may have specific requirements or breaking changes.

Before upgrading, complete the following pre-upgrade checklist:

- Review the release notes for the target version.
- Verify your Kubernetes version is supported by the target version (see
  [Version Support](index.md#version-support-matrix)). Operator 1.31 requires
  Kubernetes 1.35 or later, so upgrade Kubernetes 1.34 clusters before you
  upgrade the operator to 1.31.
- If you run a minor version that has reached end of life, upgrade one minor
  version at a time until you reach a supported version. The Helm charts and
  manifests for earlier minor versions remain available in the
  [pgedge-cnpg-dist](https://github.com/pgEdge/pgedge-cnpg-dist) repository,
  and the
  [upstream release notes](https://github.com/cloudnative-pg/cloudnative-pg/releases)
  describe each minor upgrade.
- Ensure all PostgreSQL clusters are healthy.
- Plan for brief application reconnection during primary switchover.

## Upgrading the Operator

### Using Helm

Update the Helm repository and upgrade:

```bash
helm repo update pgedge
helm upgrade cnpg pgedge/cloudnative-pg --namespace cnpg-system
```

To upgrade to a specific version:

```bash
helm upgrade cnpg pgedge/cloudnative-pg \
  --namespace cnpg-system \
  --version 0.30.0
```

If you set `image.tag` to run a rebuilt operator image, Helm keeps that
override when you upgrade, so the operator stays on the old build. Set
`image.tag` to a build of the target release, and use
`--reset-then-reuse-values` (Helm 3.14 or later) to keep your other values.
Replace `1.31.0-1` with the build you want to run:

```bash
helm upgrade cnpg pgedge/cloudnative-pg \
  --namespace cnpg-system \
  --version 0.30.0 \
  --reset-then-reuse-values \
  --set image.tag=1.31.0-1
```

### Using Manifests

Apply the new manifest version:

```bash
kubectl apply --server-side -f \
  https://raw.githubusercontent.com/pgEdge/pgedge-cnpg-dist/main/manifests/cloudnative-pg/v1.31.0/cnpg-1.31.0.yaml
```

## PostgreSQL Cluster Updates

After upgrading the operator, PostgreSQL clusters update their instance manager
automatically. The update strategy is controlled by the `primaryUpdateStrategy`
setting in your cluster spec.

### Update Strategies

| Strategy                 | Behavior                                        |
| ------------------------ | ----------------------------------------------- |
| `unsupervised` (default) | Automatic rolling update with switchover        |
| `supervised`             | Requires manual promotion after replicas update |

With `unsupervised` mode, expect a brief service interruption during the primary
switchover. Applications should handle reconnection automatically.

### Controlling Update Spread

For large deployments, spread updates across clusters to reduce resource impact:

| Setting                   | Description                    | Default   |
| ------------------------- | ------------------------------ | --------- |
| `CLUSTERS_ROLLOUT_DELAY`  | Delay between cluster rollouts | 0 seconds |
| `INSTANCES_ROLLOUT_DELAY` | Delay between instance updates | 0 seconds |

Set these in the operator configuration, in seconds. With Helm, the chart
stores them in the operator's config map and restarts the operator to apply
them. Use `--set-string`, because config map values must be strings, and set
`--version` to the chart version you already run so the command doesn't also
upgrade the operator. Replace `0.30.0` with your installed chart version:

```bash
helm upgrade cnpg pgedge/cloudnative-pg \
  --namespace cnpg-system \
  --version 0.30.0 \
  --reuse-values \
  --set-string config.data.CLUSTERS_ROLLOUT_DELAY=30 \
  --set-string config.data.INSTANCES_ROLLOUT_DELAY=10
```

## Version Compatibility

CloudNativePG follows semantic versioning. Compatibility is guaranteed within
the same minor series (patch releases only). Minor-level upgrades (e.g., 1.30 →
1.31) can introduce behavior or breaking changes. pgEdge recommends upgrading
sequentially through each minor version rather than skipping releases. Always
review the release notes and intermediate minor upgrade instructions before
upgrading.

## Verifying the Upgrade

Check the operator version:

```bash
kubectl get deployment -n cnpg-system cnpg-controller-manager -o jsonpath='{.spec.template.spec.containers[0].image}'
```

Check cluster status:

```bash
kubectl cnpg status my-cluster
```

## Rollback

If issues occur after upgrading, roll back to the previous version:

### Helm Rollback

```bash
helm rollback cnpg --namespace cnpg-system
```

### Manifest Rollback

Apply the manifest for the version you upgraded from, replacing `<VERSION>`
with that version:

```bash
kubectl apply --server-side -f \
  https://raw.githubusercontent.com/pgEdge/pgedge-cnpg-dist/main/manifests/cloudnative-pg/v<VERSION>/cnpg-<VERSION>.yaml
```

## Resources

- [pgEdge CloudNativePG documentation](https://docs.pgedge.com/cloudnativepg/)
- [CloudNativePG Upgrade Docs](https://docs.pgedge.com/cloudnativepg/v1-30/installation_upgrade/)
- [CloudNativePG Release Notes](https://docs.pgedge.com/cloudnativepg/v1-30/release_notes/)
