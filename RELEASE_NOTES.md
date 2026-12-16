# Multus CNI v4.3.2 — ReadyStack release `v4.3.2-CE-ubuntu24.04-r6`

Generated 2026-12-16 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/multuscni:v4.3.2-CE-ubuntu24.04-r6` (linux/amd64). Index digest `sha256:dfbba63ac5d87c8195a2654995ca74722065c629c498d995dba3640634f6cb92` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:762f6389d53337a007a01c36b48f547c62623ba78917e513d7f24315eff08519` [`TARGET_DIGEST.txt`].
- **Upstream:** Multus CNI v4.3.2 built from source at `v4.3.2` of https://github.com/k8snetworkplumbingwg/multus-cni — upstream notes: https://github.com/k8snetworkplumbingwg/multus-cni/releases/tag/v4.3.2 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `multuscni`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v4.3.2-CE-ubuntu24.04-r5`.

## What changed in this release

- Upstream version unchanged (v4.3.2); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/net` raised from upstream's `v0.58.0` to at least `v0.64.0` (shipped: `v0.64.0`)
  - `golang.org/x/text` at least `v0.41.0`: not raised, upstream already pins `v0.41.0` (shipped: `v0.44.0`)
  - `google.golang.org/grpc` at least `v1.83.2`: not raised, upstream already pins `v1.83.2` (shipped: `v1.83.2`)
- Multus CNI v4.3.2 is unchanged from the release this supersedes (v4.3.2-CE-ubuntu24.04-r5); this release rebuilds it. Changes: golang.org/x/net moves from v0.62.0 to v0.64.0 (CVE-2026-97044, CVE-2026-97047), the Go builder moves from golang:1.26.12-bookworm (go1.26.12) to golang:1.27.5-bookworm (go1.27.5, CVE-2026-97050), and the build uses the current ubuntu:24.04 image (sha256:71ce974fca84…), which its maintainers updated after v4.3.2-CE-ubuntu24.04-r5 was built on sha256:261d8cb462e9…. Settings are those of v4.3.2-CE-ubuntu24.04-r5. The image keeps no data and uses no volumes: run this image in place of the old one with the same arguments.

## Security status at release (measured 2026-12-16)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `multuscni` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/multuscni:v4.3.2-CE-ubuntu24.04-r6` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:762f6389d53337a007a01c36b48f547c62623ba78917e513d7f24315eff08519`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 6 of 6 runbook checks passed (6 authored) on the stack's 3-node integration cluster, recorded 2026-10-29T02:34:55Z [`docs/validation/test-results.json`, from the run's record `docs/stack/RUNBOOK_EVIDENCE.json`]. They are the checks of the stack's operator runbook that name this component; no container of this image was started on its own for them. The record does not show this release's image (`sha256:762f6389d53337a007a01c36b48f547c62623ba78917e513d7f24315eff08519`) in that run: it lists the component's images as they were then, an earlier build or a tag, so the checks describe the component, not this digest.
- Failed cases are listed in `docs/validation/FAILED_TESTS.md`.

## Known issues

- None recorded.

## Defects fixed

- 2 problems found before release and fixed before it shipped (2 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/multuscni:v4.3.2-CE-ubuntu24.04-r6
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

