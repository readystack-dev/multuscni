# Provenance — Multus CNI (`v4.3.2-CE-ubuntu24.04-r5`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/k8snetworkplumbingwg/multus-cni
- Revision built: `v4.3.2` (commit `1d81062afcb32eb7290fa28bcbc482c3d0c5cae9`)
- Source tree: `e0f3ab4e4ec869c7bcc00c31d2acf5a075aee8ef7e25ee5783bc99b188105722` over 159 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796790068` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/multuscni:v4.3.2-CE-ubuntu24.04-r5` — index digest `sha256:8546c1135908e72e7b52e578a1ed0bb0fbc2087bd6da4ed9215b07b74969bd07` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:aea940111082336022afa22ab61bf1e8851f542fae06ff9cb3dbd125120e1811` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/multuscni:v4.3.2-CE-ubuntu24.04-r5`

## Pinned inputs, and why

- 26 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 4, pins in the kit's dockerfiles 8, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-multuscni-v4.3.2-CE-ubuntu24.04-r5.trail.json`, published beside this archive and signed with the release key (`ReadyStack-multuscni-v4.3.2-CE-ubuntu24.04-r5.trail.json.sigstore`), and readable at https://readystack.dev/products/multuscni/trail/v4.3.2-CE-ubuntu24.04-r5.

