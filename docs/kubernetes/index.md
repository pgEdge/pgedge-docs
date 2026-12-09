# pgEdge Enterprise Postgres for Kubernetes

pgEdge Enterprise Postgres for Kubernetes runs Postgres across one or more
Kubernetes® clusters, with every region able to accept writes. It builds on
[CloudNativePG™](https://cloudnative-pg.io/), the open-source Kubernetes
operator for Postgres hosted by the Cloud Native Computing Foundation (CNCF).

pgEdge Enterprise Postgres for Kubernetes has three parts:

- [pgEdge Enterprise Postgres images](../container-images/postgres-images.md)
  for Postgres 16, 17, and 18 on amd64 and arm64. The images are built from the
  same pgEdge packages used for virtual machines and bare metal, so the same
  tested set of extensions runs everywhere, and pgEdge
  [keeps them current and patched](#keeping-postgres-current-and-secure).
- the [pgEdge Helm chart](../pgedge-helm/index.md), which deploys pgEdge
  Enterprise Postgres in several high-availability architectures using the
  CloudNativePG operator and cert-manager.
- pgEdge's distribution of the CloudNativePG operator, rebuilt from upstream
  source, tested with pgEdge images, and supported by pgEdge.

The images include the pgEdge extensions that make multi-region deployments
work: [Spock](../spock-v5/index.md) for active-active replication,
[LOLOR](../lolor/index.md) for replicating large objects, and
[Snowflake](../snowflake/index.md) for globally unique sequences.

## Getting Started

To deploy pgEdge Enterprise Postgres for Kubernetes:

1. Install pgEdge's distribution of the CloudNativePG operator, as described
   in [Installing the Operator](install.md).
2. Install the pgEdge Helm chart, as described in the
   [pgEdge Helm documentation](../pgedge-helm/index.md).

You can evaluate pgEdge Enterprise Postgres on your own infrastructure with a
[30-day enterprise evaluation](https://www.pgedge.com/download/enterprise-evaluation).

## Deployment Architectures

The pgEdge Helm chart supports the following architectures:

- a single region with a primary instance and one or more standby instances.
- multiple regions with Spock active-active replication, where each region
  accepts writes.
- deployments that span separate Kubernetes clusters, in the same cloud, in
  different clouds, or on premises.

You can start with a single region and add regions later without downtime.

## How High Availability Works

pgEdge Enterprise Postgres for Kubernetes combines two layers of
availability. Within a region, the CloudNativePG operator runs a primary
instance with standby instances and handles failover automatically. Across
regions, Spock replicates changes so that every region stays writable, even
when another region is unavailable.

The two layers work together during routine maintenance. Before you drain a
Kubernetes node that runs the primary instance, the operator switches over to a
standby instance. When you apply a Postgres minor upgrade, the operator updates
the standby instances first and then updates the primary. By default, it
restarts the primary in place; set `primaryUpdateMethod` to `switchover` in the
cluster specification to switch over to an updated standby instead. Spock
copies its replication slots to the standby instances, so replication continues
after a switchover once those copies are ready, and the other regions keep
accepting writes throughout.

!!! note "Multi-region writes and conflicts"

    When more than one region writes to the same rows, Spock resolves
    conflicts using well-defined rules. Application design still matters:
    having each region own the rows it writes avoids most conflicts.

## Keeping Postgres Current and Secure

pgEdge maintains the pgEdge Enterprise Postgres images, so you can keep your
clusters current and patched without building or securing images yourself.
pgEdge publishes updated images for:

- new Postgres minor releases.
- new releases of Spock and the other extensions included in the images.
- security fixes in the operating system packages of the base image.

Each image is built from pinned, tested versions of pgEdge Enterprise Postgres
packages for both amd64 and arm64. pgEdge tests the images with an automated
suite that checks Postgres, the image entry points, and key extensions; scans
them for vulnerabilities with [Trivy](https://trivy.dev/); and signs each image
with [Sigstore](https://www.sigstore.dev/) cosign before any tag points to it.
The [changelog](https://github.com/pgEdge/postgres-images/blob/main/CHANGELOG.md)
lists what changed in each release.

Every image has an immutable tag, such as `18.7-spock5.0.15-standard-1`. The
final number increases when pgEdge rebuilds an image with the same Postgres and
Spock versions, for example to pick up operating system security fixes. Mutable
tags, such as `18-spock5-standard`, always point to the latest image for a
release line. See
[Image Tags](../container-images/postgres-images.md#image-tags) for the full
format.

In production, set `pgEdge.clusterSpec.imageName` in your pgEdge Helm values to
a full image reference with an immutable tag, such as
`ghcr.io/pgedge/pgedge-postgres:18.7-spock5.0.15-standard-1`, so every instance
runs the same image and updates happen only when you choose. To apply an
update, change the image reference, including any per-node
`clusterSpec.imageName` overrides, and run `helm upgrade`. The operator then
performs a rolling update, as described in
[How High Availability Works](#how-high-availability-works).
The Postgres upgrade guide in
the [pgEdge Helm documentation](../pgedge-helm/index.md) covers minor and major
version upgrades.

## Networking Between Clusters

When a deployment spans separate Kubernetes clusters, each pgEdge node needs a
stable, secure network path to the Postgres port of every other node. Spock
only requires reachable Postgres endpoints protected by TLS, so it works with
the cross-cluster networking approach your platform already uses. The
following table describes common approaches:

| Approach | How It Works |
| -------- | ------------ |
| Load balancers | Expose each node's Postgres service through an internal load balancer, and connect the networks with VPC peering, a transit gateway, or a VPN. Give each node a stable DNS name, for example with [ExternalDNS](https://github.com/kubernetes-sigs/external-dns). No networking software is shared across clusters. |
| Multi-Cluster Services (MCS) API | The Kubernetes [Multi-Cluster Services API](https://multicluster.sigs.k8s.io/concepts/multicluster-services-api/) exports a Service from one cluster so that other clusters reach it through a `clusterset.local` DNS name. Implementations include Cilium Cluster Mesh, Submariner, and managed offerings such as GKE multi-cluster Services. |
| Connected pod networks | [Cilium Cluster Mesh](https://cilium.io/) connects clusters that all run Cilium. [Submariner](https://submariner.io/), a CNCF project, links clusters that run any network plugin through encrypted tunnels. |
| Service mesh | [Istio](https://istio.io/) and [Linkerd](https://linkerd.io/) route traffic between clusters for teams that already run them. |
| Application-layer network | [Skupper](https://skupper.io/) connects services across clusters without changing the underlying network. |

Whichever approach you choose, set each node's `hostname` in the pgEdge Helm
values to the name that the other clusters use to reach it. If that name is not
reachable from inside the node's own cluster, as is common with load balancers,
also set `internalHostname` to a cluster-local name. For a step-by-step
example, see the multi-cluster deployment guide in the
[pgEdge Helm documentation](../pgedge-helm/index.md).

## About the CloudNativePG Operator

[CloudNativePG](https://cloudnative-pg.io/) is a
[CNCF Incubating project](https://www.cncf.io/projects/cloudnativepg/) that
provides a Kubernetes operator for managing PostgreSQL clusters. The operator
handles provisioning, high availability, backup and recovery, and day-2
operations.

pgEdge rebuilds the operator and the Barman Cloud plugin from upstream source
and publishes the images to the
[pgEdge Container Registry](../container-images/index.md). pgEdge also
redistributes the upstream Helm charts and manifests, configured to use those
images, and distributes the `kubectl cnpg` plugin through a pgEdge Krew index.

For operator reference documentation, see:

- the [CloudNativePG documentation](https://docs.pgedge.com/cloudnativepg/).
- the [Barman Cloud plugin documentation](https://docs.pgedge.com/barman-cloud-plugin/).

To configure backups, which use the Barman Cloud plugin, see the backup guide
in the [pgEdge Helm documentation](../pgedge-helm/index.md).

!!! note

    pgEdge's distribution of the CloudNativePG operator is **not affiliated
    with, endorsed by, or sponsored by** the CloudNativePG project, the Cloud
    Native Computing Foundation, or The Linux Foundation.

## Version Support Matrix

### CloudNativePG and Kubernetes Versions

The following table shows the Kubernetes versions that each supported
CloudNativePG version supports:

| CloudNativePG Version | Kubernetes 1.34 | Kubernetes 1.35 | Kubernetes 1.36 |
| --------------------- | --------------- | --------------- | --------------- |
| 1.30.x                | Yes             | Yes             | Yes             |

The latest supported release is 1.30.2. See
[Installing the Operator](install.md#installation-methods) for the Helm chart
and manifest versions that install it.

These versions align with the
[CloudNativePG supported releases](https://docs.pgedge.com/cloudnativepg/v1-30/supported_releases/).
Minor versions that have reached end of life upstream are no longer supported.
If you run one, [upgrade](upgrade.md) to a supported version.

### PostgreSQL Versions

All supported CloudNativePG versions support pgEdge Enterprise Postgres
versions 16, 17, and 18.

## Building and Testing

pgEdge builds the operator images from upstream release tags without changing
the source code, using a newer Go toolchain release that includes security
fixes to the Go standard library. The Helm charts, manifests, and
`kubectl cnpg` plugin that pgEdge distributes default to images in
`ghcr.io/pgedge/`. pgEdge scans the images with [Trivy](https://trivy.dev/) and
signs each Helm chart release with GPG. Images carry a pgEdge build number,
such as `1.30.2-1`, and an existing tag is never overwritten.

Every change to the distribution runs automated tests on every supported
operator and Kubernetes version. The tests include:

- the upstream CloudNativePG end-to-end test suite, run with pgEdge Enterprise
  Postgres images, excluding tests that need infrastructure the test
  environment does not provide.
- the [pgEdge Helm](../pgedge-helm/index.md) integration test suite.
- an admission policy on every test cluster that blocks Postgres clusters that
  specify an image other than a pgEdge Enterprise Postgres image.

The build workflows, tests, and version matrix are public in the
[pgedge-cnpg-dist](https://github.com/pgEdge/pgedge-cnpg-dist) repository.

## Running Other pgEdge Components on Kubernetes

pgEdge publishes container images for other pgEdge components to the
[pgEdge Container Registry](../container-images/index.md). You can run these
images as your own Kubernetes deployments alongside your database, including:

- [ACE](../ace/index.md), which verifies and repairs data across pgEdge nodes.
- the [pgEdge Postgres MCP Server](../pgedge-postgres-mcp-server/index.md),
  which connects AI agents to Postgres through the Model Context Protocol.
- the [pgEdge RAG Server](../pgedge-rag-server/index.md), which provides a
  retrieval-augmented generation API over your data.
- the [AI DBA Workbench](../ai-dba-workbench/index.md), which monitors and
  troubleshoots your Postgres databases with optional AI assistance.

## Open Source and Support

Spock, LOLOR, Snowflake, and the pgEdge Helm chart are open source under the
PostgreSQL License. pgEdge's distribution of the CloudNativePG operator is
available under the upstream project's Apache License 2.0.

pgEdge Enterprise subscriptions include 24x7x365 support from Postgres experts
with defined response times, including:

- installation and configuration assistance.
- troubleshooting operator and cluster issues.
- upgrade guidance between versions.
- integration with pgEdge Enterprise Postgres images.

For support inquiries, contact [support@pgedge.com](mailto:support@pgedge.com).

## Resources

- [pgEdge distribution of CloudNativePG on GitHub](https://github.com/pgEdge/pgedge-cnpg-dist)
- [pgEdge Helm on GitHub](https://github.com/pgEdge/pgedge-helm)
- [pgEdge Enterprise Postgres images on GitHub](https://github.com/pgEdge/postgres-images)

---

The CloudNativePG™ name and logos are trademarks of The Linux Foundation.
Kubernetes® is a registered trademark of The Linux Foundation. Postgres and
PostgreSQL are trademarks or registered trademarks of the PostgreSQL Community
Association of Canada.
