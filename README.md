[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fflannelcniplugin-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/flannelcniplugin) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/flannelcniplugin)](https://hub.docker.com/r/readystack/flannelcniplugin)

# flannel CNI plugin: ReadyStack build kit

The offline build kit for the Docker image `readystack/flannelcniplugin:v1.9.1-flannel3-CE-ubuntu24.04-r6`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v1.9.1-flannel3-CE-ubuntu24.04-r6](https://github.com/readystack-dev/flannelcniplugin/releases/tag/v1.9.1-flannel3-CE-ubuntu24.04-r6)
- Image: [`docker.io/readystack/flannelcniplugin:v1.9.1-flannel3-CE-ubuntu24.04-r6`](https://hub.docker.com/r/readystack/flannelcniplugin/tags), manifest digest `sha256:f07396f58946b9a03d154976ddaf82980c6e6d88d49444b9c38e3a4a68691ae5`
- Product page: https://readystack.dev/products/flannelcniplugin
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=flannelcniplugin

## The image

Used as the install-cni-plugin init container of the kube-flannel DaemonSet (product-kits/kubevirt-stack/install/network/kube-flannel.yml): `cp -f /flannel /opt/cni/bin/flannel` with the host's /opt/cni/bin mounted. The image's default user is the unprivileged flannelcniplugin (uid 999); the init container sets runAsUser: 0, because /opt/cni/bin on the host belongs to root.

## Who uses flannel CNI plugin and why

Kubernetes cluster operators who use flannel for pod networking.

The flannel CNI plugin connects each new pod to the flannel network: it reads the subnet flannel leased to the host and configures a standard CNI plugin, such as bridge, with it.

A typical use: When the container runtime starts a pod on a node running flannel, it calls the flannel CNI plugin. The plugin reads the node's flannel subnet settings and delegates to the bridge plugin, which gives the pod an address from that subnet, so new pods join the cluster network with no manual setup.

From the upstream project's own description: https://github.com/flannel-io/cni-plugin.

flannel CNI plugin is distributed under its upstream licence (Apache-2.0); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v1.9.1-flannel3-CE-ubuntu24.04-r6 release](https://github.com/readystack-dev/flannelcniplugin/releases/tag/v1.9.1-flannel3-CE-ubuntu24.04-r6): `ReadyStack-flannelcniplugin-v1.9.1-flannel3-CE-ubuntu24.04-r6.tar.gz` (434.5 MB), SHA-256 `34ca777a2f3c796e8866f7772d6f436bb23476be0d99ea1e1e8ed40e6f6493fc`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-flannelcniplugin-v1.9.1-flannel3-CE-ubuntu24.04-r6.rebuild.json.sigstore ReadyStack-flannelcniplugin-v1.9.1-flannel3-CE-ubuntu24.04-r6.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-flannelcniplugin-v1.9.1-flannel3-CE-ubuntu24.04-r6.tar.gz
cd v1.9.1-flannel3-CE-ubuntu24.04-r6
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-flannelcniplugin-v1.9.1-flannel3-CE-ubuntu24.04-r6.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/flannelcniplugin/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
