# Installing the Operator

This page covers how to install pgEdge's distribution of the CloudNativePG™
operator for use with pgEdge Enterprise Postgres for Kubernetes.

## Prerequisites

Before installing, ensure you have:

- A Kubernetes cluster (see [Version Support](index.md#version-support-matrix)
  for supported versions)
- `kubectl` configured to access your cluster
- Cluster admin permissions to install CRDs and operators

## Installation Methods

pgEdge currently distributes the following CloudNativePG operator versions:

| Operator Version | Helm Chart Version | Manifest Version | Upstream Release           |
| ---------------- | ------------------ | ---------------- | -------------------------- |
| 1.31.0           | 0.30.0             | v1.31.0          | [CloudNativePG v1.31.0][1] |
| 1.30.3           | None               | v1.30.3          | [CloudNativePG v1.30.3][2] |

[1]: https://github.com/cloudnative-pg/cloudnative-pg/releases/tag/v1.31.0
[2]: https://github.com/cloudnative-pg/cloudnative-pg/releases/tag/v1.30.3

Operator 1.31 requires Kubernetes 1.35 or later. The default commands on this
page install 1.31.0, so on Kubernetes 1.34 install a 1.30 release instead:
either the v1.30.3 manifest, or chart 0.29.2, which installs operator 1.30.2.
No Helm chart ships operator 1.30.3.

Earlier patch releases remain available in the
[manifests directory](https://github.com/pgEdge/pgedge-cnpg-dist/tree/main/manifests/cloudnative-pg)
and from `helm search repo pgedge/cloudnative-pg --versions`. Install the
latest patch release unless you have a specific reason not to.

!!! note "pgEdge build numbers in image tags"

    Starting with CloudNativePG 1.30.2, pgEdge operator images carry a pgEdge
    build number after the upstream version, for example
    `ghcr.io/pgedge/cloudnative-pg:1.30.2-1`. Build numbers let pgEdge rebuild
    an image from the same upstream release to deliver security fixes without
    waiting for a new upstream release. Each rebuild receives the next build
    number, and an existing tag is never overwritten.

    pgEdge does not publish a new Helm chart or manifest for a rebuilt image,
    so the chart and manifest for a release keep referencing the build they
    shipped with. To run a newer build, check the available tags in the
    [pgEdge Container Registry](https://github.com/pgEdge/pgedge-cnpg-dist/pkgs/container/cloudnative-pg)
    and set the image tag yourself. With Helm, set `image.tag` and keep the
    chart version you already run. In this example, replace `0.30.0` with your
    installed chart version and `1.31.0-2` with the build you want to run:

    ```bash
    helm upgrade cnpg pgedge/cloudnative-pg \
      --namespace cnpg-system \
      --version 0.30.0 \
      --reuse-values \
      --set image.tag=1.31.0-2
    ```

    With manifests, change the operator image tag in the manifest before you
    apply it.

You can install CloudNativePG using Helm (recommended), Kubernetes manifests,
or the GitHub Release artifacts.

### Using Helm (Recommended)

Helm provides the most flexible installation with configurable options.

The following charts are available from the pgEdge Helm repository:

| Chart                        | Description                |
| ---------------------------- | -------------------------- |
| `pgedge/cloudnative-pg`      | CloudNativePG operator     |
| `pgedge/pgedge`              | pgEdge Helm chart for Postgres clusters |
| `pgedge/plugin-barman-cloud` | Barman Cloud backup plugin |

Add the pgEdge Helm chart repository:

```bash
helm repo add pgedge https://pgedge.github.io/charts
helm repo update
```

To install the operator:

```bash
helm install cnpg pgedge/cloudnative-pg \
  --namespace cnpg-system \
  --create-namespace
```

To install a specific version of the operator:

```bash
helm install cnpg pgedge/cloudnative-pg \
  --namespace cnpg-system \
  --create-namespace \
  --version 0.30.0
```

### Using Manifests

For a quick installation without Helm, apply the manifest directly:

```bash
kubectl apply --server-side -f \
  https://raw.githubusercontent.com/pgEdge/pgedge-cnpg-dist/main/manifests/cloudnative-pg/v1.31.0/cnpg-1.31.0.yaml
```

This installs the operator in the `cnpg-system` namespace.

#### Installing from GitHub Releases

Alternatively, download charts directly from
[GitHub Releases](https://github.com/pgEdge/pgedge-cnpg-dist/releases):

```bash
curl -LO https://github.com/pgEdge/pgedge-cnpg-dist/releases/download/cloudnative-pg-v0.30.0/cloudnative-pg-0.30.0.tgz
```

Each chart release is signed with GPG. Before you install the chart, download
the pgEdge public key into a keyring file and the provenance file attached to
the same release, and then verify the chart against that keyring:

```bash
curl -sL https://github.com/pgEdge/pgedge-cnpg-dist/releases/download/cloudnative-pg-v0.30.0/pubkey.asc | gpg --dearmor > pgedge.gpg
curl -LO https://github.com/pgEdge/pgedge-cnpg-dist/releases/download/cloudnative-pg-v0.30.0/cloudnative-pg-0.30.0.tgz.prov
helm verify --keyring pgedge.gpg cloudnative-pg-0.30.0.tgz
```

After the verification succeeds, install the chart:

```bash
helm install cnpg cloudnative-pg-0.30.0.tgz \
  --namespace cnpg-system \
  --create-namespace
```

## Verifying the Installation

Check that the operator is running:

```bash
kubectl get deployments -n cnpg-system
```

You should see the controller manager deployment with ready replicas:

```bash
NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
cnpg-controller-manager   1/1     1            1           1m
```

## Installing the Barman Cloud Plugin

The Barman Cloud plugin adds backup, restore, and WAL archiving to
CloudNativePG clusters through the CNPG-I plugin interface. pgEdge Enterprise
Postgres images do not include Barman, so the plugin is required if you want
backups or WAL archiving.

pgEdge currently distributes the following plugin versions:

| Chart Version | Plugin Version |
| ------------- | -------------- |
| 0.9.0         | [v0.16.0][b1]  |
| 0.8.1         | [v0.15.1][b2]  |

[b1]: https://github.com/cloudnative-pg/plugin-barman-cloud/releases/tag/v0.16.0
[b2]: https://github.com/cloudnative-pg/plugin-barman-cloud/releases/tag/v0.15.1

### Prerequisites

- CloudNativePG operator **1.26 or newer** must already be installed.
- [cert-manager](https://cert-manager.io/) must be installed and ready — the
  plugin uses it to issue TLS certificates.
- The plugin **must** be installed in the same namespace as the CloudNativePG
  operator (typically `cnpg-system`).

### Using Helm

Install the plugin from the pgEdge Helm repository:

```bash
helm install plugin-barman-cloud pgedge/plugin-barman-cloud \
  --namespace cnpg-system
```

To install a specific version:

```bash
helm install plugin-barman-cloud pgedge/plugin-barman-cloud \
  --namespace cnpg-system \
  --version 0.9.0
```

Verify the deployment:

```bash
kubectl rollout status deployment -n cnpg-system plugin-barman-cloud
```

### Using Manifests

Apply the plugin manifest:

```bash
kubectl apply --server-side -f \
  https://raw.githubusercontent.com/pgEdge/pgedge-cnpg-dist/main/manifests/plugin-barman-cloud/v0.16.0/manifest.yaml
```

Verify the deployment:

```bash
kubectl rollout status deployment -n cnpg-system barman-cloud
```

To configure backups for a pgEdge cluster, see the backup guide in the
[pgEdge Helm documentation](../pgedge-helm/index.md). For plugin reference
information, see the
[Barman Cloud plugin documentation](https://docs.pgedge.com/barman-cloud-plugin/).

## Installing the kubectl Plugin

The `kubectl-cnpg` plugin extends kubectl with commands for managing
CloudNativePG clusters.

### Using Krew (Recommended)

[Krew](https://krew.sigs.k8s.io/) is the plugin manager for kubectl. Install the
plugin from the pgEdge Krew index:

```bash
# Add the pgEdge Krew index
kubectl krew index add pgedge https://github.com/pgEdge/krew-index.git

# Install the cnpg plugin
kubectl krew install pgedge/cnpg
```

To update the plugin:

```bash
kubectl krew upgrade pgedge/cnpg
```

### Manual Installation

Download pre-built binaries from
[GitHub Releases](https://github.com/pgEdge/pgedge-cnpg-dist/releases?q=kubectl-cnpg&expanded=true)
and follow the instructions attached to the release.

### Basic Usage

```bash
# Check cluster status
kubectl cnpg status my-cluster

# Promote a replica
kubectl cnpg promote my-cluster my-replica

# Create a backup
kubectl cnpg backup my-cluster
```

For complete plugin documentation, see the
[CloudNativePG kubectl Plugin docs](https://docs.pgedge.com/cloudnativepg/v1-30/kubectl-plugin/).

## High Availability

For production deployments, run multiple operator replicas for high
availability. The operator uses leader election to ensure only one instance is
active at a time.

With Helm:

```bash
helm install cnpg pgedge/cloudnative-pg \
  --namespace cnpg-system \
  --create-namespace \
  --set replicaCount=3
```

## Next Steps

- [Create your first PostgreSQL cluster](https://docs.pgedge.com/cloudnativepg/v1-30/quickstart/)
- [Configure backups](https://docs.pgedge.com/cloudnativepg/v1-30/backup/)
- [Set up monitoring](https://docs.pgedge.com/cloudnativepg/v1-30/monitoring/)

## Resources

- [pgEdge CloudNativePG documentation](https://docs.pgedge.com/cloudnativepg/)
- [pgEdge Barman Cloud plugin documentation](https://docs.pgedge.com/barman-cloud-plugin/)
- [pgEdge distribution of CloudNativePG on GitHub](https://github.com/pgEdge/pgedge-cnpg-dist)
- [pgEdge Krew Index](https://github.com/pgEdge/krew-index)
- [CloudNativePG Installation Docs](https://docs.pgedge.com/cloudnativepg/v1-30/installation_upgrade/)
