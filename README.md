# Vasle — third-party source and license materials

This public repository is a source-offer companion for the Vasle Android client-only Xray proof build. It contains third-party source, the client-only Xray patch, license inventories, notices, and integrity metadata. It does **not** contain proprietary Vasle application source.

## Publication status

The corresponding-source package, `vasle-third-party-source-package.zip`, is published in the repository root. Its SHA-256 is:

`ce5e9f5e64ba6ec43356e3363c33736748586791a3f902fbe9da334f7e834e02`

The published ZIP was downloaded independently from the repository's `main` branch and its SHA-256 matched the expected value. This verifies the downloaded package's byte-for-byte integrity against the locally prepared package; it does not by itself establish legal sufficiency for every binary or release.

## Contents of the ZIP package

The ZIP contains the following corresponding-source and metadata files:

- `xray-core-client-only-source.tar.gz` — Xray-core full source snapshot at upstream commit `676eaf66f8f05d4d558ee7a74b4736623d3feeb9`, including its license file.
- `gopher-luar-source.tar.gz` — gopher-luar source snapshot at `v1.0.11`, including its license file.
- `libxray-wrapper-source.tar.gz` — libXray wrapper source at upstream commit `5a0f7d8d1c28b34afb5727b04b26a10f6dbac7e3`, with its license. Generated AAR/JAR binaries, GeoIP/GeoSite data blobs, and Python bytecode caches are excluded.
- `xray-client-only.patch` — client-only patch applied to the Xray source.
- `SHA256SUMS` — integrity hashes for the source archives and patch contained in the ZIP.

## Repository files

- `vasle-third-party-source-package.zip` — complete prepared third-party source package described above.
- `THIRD_PARTY_NOTICES.md` — third-party license notices and scope.
- `MPL-COVERED-SOURCES.md` — MPL source mapping and modified Xray file list.
- `xray-client-licenses.csv`, `libxray-client-licenses.csv`, `gomobile-tool-licenses.csv` — dependency inventories; rows are module, immutable license URL, SPDX identifier.
- `client-only-patch-summary.json` — exact patch metadata. The corresponding patch file is inside the ZIP.
- `SHA256SUMS` — hashes of the source archives and patch inside the ZIP; these entries are not paths to separate root-level files.

## Important

MPL-2.0 is file-level copyleft. Covered source files and modifications must be made available to recipients under the license terms. The inclusion of third-party source does not relicense proprietary Vasle application code. This repository is a technical compliance aid, not legal advice or legal approval. The distribution gate remains closed pending human legal review of the exact shipped binary, dependencies, notices, and source offer.

## Pinned upstream references

- Xray-core: https://github.com/XTLS/Xray-core/tree/676eaf66f8f05d4d558ee7a74b4736623d3feeb9
- libXray: https://github.com/XTLS/libXray/tree/5a0f7d8d1c28b34afb5727b04b26a10f6dbac7e3
- gopher-luar: https://github.com/layeh/gopher-luar/tree/v1.0.11
