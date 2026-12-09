# Provenance — flannel CNI plugin (`v1.9.1-flannel3-CE-ubuntu24.04-r6`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/flannel-io/cni-plugin
- Revision built: `v1.9.1-flannel3` (commit `b380f201008e9bed159703846cf10d3c50b4f9ce`)
- Source tree: `0a7880b2dc90b22720e84af9cc7fe703812caf54d2c51fd01849a861d6fc7508` over 26 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796786732` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/flannelcniplugin:v1.9.1-flannel3-CE-ubuntu24.04-r6` — index digest `sha256:f07396f58946b9a03d154976ddaf82980c6e6d88d49444b9c38e3a4a68691ae5` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:ddd7c6be30e08c628d3ba1cbbcda49cb92f03b7a2fb1098efcc7759572e07323` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/flannelcniplugin:v1.9.1-flannel3-CE-ubuntu24.04-r6`

## Pinned inputs, and why

- 20 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 1, pins in the kit's dockerfiles 5, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-flannelcniplugin-v1.9.1-flannel3-CE-ubuntu24.04-r6.trail.json`, published beside this archive and signed with the release key (`ReadyStack-flannelcniplugin-v1.9.1-flannel3-CE-ubuntu24.04-r6.trail.json.sigstore`), and readable at https://readystack.dev/products/flannelcniplugin/trail/v1.9.1-flannel3-CE-ubuntu24.04-r6.

