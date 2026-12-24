# Provenance — Multus CNI (`v4.3.2-CE-ubuntu24.04-r7`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/k8snetworkplumbingwg/multus-cni
- Revision built: `v4.3.2` (commit `1d81062afcb32eb7290fa28bcbc482c3d0c5cae9`)
- Source tree: `e0f3ab4e4ec869c7bcc00c31d2acf5a075aee8ef7e25ee5783bc99b188105722` over 159 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1798106679` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/multuscni:v4.3.2-CE-ubuntu24.04-r7` — index digest `sha256:dec4f500333f5dadb71fa61e1d031dc21a1dcd53274fb92028f37f73905a1111` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:044968a0ef3e0ed4ed40fcde27bc51edef5d23674512ab6cd501f24e5577f7ab` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/multuscni:v4.3.2-CE-ubuntu24.04-r7`

## Pinned inputs, and why

- 27 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 3, dependency versions readystack sets 4, pins in the kit's dockerfiles 8, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-multuscni-v4.3.2-CE-ubuntu24.04-r7.trail.json`, published beside this archive and signed with the release key (`ReadyStack-multuscni-v4.3.2-CE-ubuntu24.04-r7.trail.json.sigstore`), and readable at https://readystack.dev/products/multuscni/trail/v4.3.2-CE-ubuntu24.04-r7.

