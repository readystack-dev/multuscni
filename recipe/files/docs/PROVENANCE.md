# Provenance — Multus CNI (`v4.3.2-CE-ubuntu24.04-r4`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/k8snetworkplumbingwg/multus-cni
- Revision built: `v4.3.2` (commit `1d81062afcb32eb7290fa28bcbc482c3d0c5cae9`)
- Source tree: `e0f3ab4e4ec869c7bcc00c31d2acf5a075aee8ef7e25ee5783bc99b188105722` over 159 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796194180` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/multuscni:v4.3.2-CE-ubuntu24.04-r4` — index digest `sha256:9ea31f315db409dee482a210a4c66a6458c6bd00595dd7904427aa77fd54fb61` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:1a8e00ae8869af658237ca3e72bf83f4f7e72a349cedb42ab2557e0d904a96ca` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/multuscni:v4.3.2-CE-ubuntu24.04-r4`

## Pinned inputs, and why

- 25 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 3, pins in the kit's dockerfiles 8, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-multuscni-v4.3.2-CE-ubuntu24.04-r4.trail.json`, published beside this archive and signed with the release key (`ReadyStack-multuscni-v4.3.2-CE-ubuntu24.04-r4.trail.json.sigstore`), and readable at https://readystack.dev/products/multuscni/trail/v4.3.2-CE-ubuntu24.04-r4.

