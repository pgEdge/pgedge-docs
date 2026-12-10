# Containers & Kubernetes

pgEdge provides container images and Kubernetes® tooling for running pgEdge
Enterprise Postgres and other pgEdge components in containerized environments.

## pgEdge Enterprise Postgres for Kubernetes

Run Postgres across one or more Kubernetes clusters, with every region able to
accept writes. pgEdge Enterprise Postgres for Kubernetes combines pgEdge
Enterprise Postgres images, the pgEdge Helm chart, and pgEdge's distribution of
the CloudNativePG™ operator.

pgEdge Enterprise Postgres for Kubernetes includes:

- single-region deployments with standby instances and automatic failover.
- multi-region deployments with Spock active-active replication.
- deployments that span separate Kubernetes clusters.
- commercial support from pgEdge.

[Get started with pgEdge Enterprise Postgres for Kubernetes](../kubernetes/index.md)

## pgEdge Helm

Deploy pgEdge Enterprise Postgres clusters on Kubernetes with the pgEdge Helm
chart, which configures Spock replication between nodes for you.

[Learn more about pgEdge Helm](../pgedge-helm/index.md)

## pgEdge Container Registry

Access pgEdge container images from the pgEdge Container Registry, including
Postgres images, AI Toolkit components, and supporting tools.

The Container Registry features:

- pre-built images with extensions installed.
- multi-architecture support (amd64, arm64).
- regular security updates.

[Browse the pgEdge Container Registry](../container-images/index.md)

---

The CloudNativePG™ name and logos are trademarks of The Linux Foundation.
Kubernetes® is a registered trademark of The Linux Foundation.
