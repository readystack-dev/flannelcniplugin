# flannel CNI plugin v1.9.1-flannel3 — ReadyStack release `v1.9.1-flannel3-CE-ubuntu24.04-r9`

Generated 2026-12-24 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/flannelcniplugin:v1.9.1-flannel3-CE-ubuntu24.04-r9` (linux/amd64). Index digest `sha256:0809cf3862b147afdd4068879b74e618b40db52a9c2fa36b5a13725a639ccccb` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:08e357713779789d03f1095c339034dfc57eae57b6d11bd993d07e18532fe792` [`TARGET_DIGEST.txt`].
- **Upstream:** flannel CNI plugin v1.9.1-flannel3 built from source at `v1.9.1-flannel3` of https://github.com/flannel-io/cni-plugin — upstream notes: https://github.com/flannel-io/cni-plugin/releases/tag/v1.9.1-flannel3 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `flannelcniplugin`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v1.9.1-flannel3-CE-ubuntu24.04-r8`.

## What changed in this release

- Upstream version unchanged (v1.9.1-flannel3); ReadyStack rebuild.
- flannel CNI plugin v1.9.1-flannel3 is unchanged from the release this supersedes (v1.9.1-flannel3-CE-ubuntu24.04-r8); this release rebuilds it. Changes: libc6 moves from 2.39-0ubuntu8.13 to 2.39-0ubuntu8.14 (UBUNTU-CVE-2026-146837). Settings are those of v1.9.1-flannel3-CE-ubuntu24.04-r8. The image keeps no data and uses no volumes: run this image in place of the old one with the same arguments.

## Security status at release (measured 2026-12-24)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `flannelcniplugin` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/flannelcniplugin:v1.9.1-flannel3-CE-ubuntu24.04-r9` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:08e357713779789d03f1095c339034dfc57eae57b6d11bd993d07e18532fe792`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 5 of 5 runbook checks passed (5 authored) on the stack's 3-node integration cluster, recorded 2026-10-29T02:34:55Z [`docs/validation/test-results.json`, from the run's record `docs/stack/RUNBOOK_EVIDENCE.json`]. They are the checks of the stack's operator runbook that name this component; no container of this image was started on its own for them. The record does not show this release's image (`sha256:08e357713779789d03f1095c339034dfc57eae57b6d11bd993d07e18532fe792`) in that run: it lists the component's images as they were then, an earlier build or a tag, so the checks describe the component, not this digest.
- Failed cases are listed in `docs/validation/FAILED_TESTS.md`.

## Known issues

- None recorded.

## Defects fixed

- 1 problem found before release and fixed before it shipped (1 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/flannelcniplugin:v1.9.1-flannel3-CE-ubuntu24.04-r9
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

