# Vasle — third-party source and license materials

This public repository is a source-offer companion for the Vasle Android client-only Xray proof build. It is intended to contain third-party source, the client-only Xray patch, license inventories, notices, and integrity metadata. It does **not** contain proprietary Vasle application source.

## Publication status — incomplete

The repository has been initialized with notices, license inventories, and patch metadata. The complete corresponding-source package has been prepared as a single ZIP file (`vasle-third-party-source-package.zip`, SHA-256 `ce5e9f5e64ba6ec43356e3363c33736748586791a3f902fbe9da334f7e834e02`). That binary package is **not yet uploaded**: the connected GitHub interface available in this session supports text-file writes but not binary-file uploads. Upload that ZIP to the repository root; until it is publicly present and independently verified, this repository is **not a complete corresponding-source offer** and must not be relied on as satisfying any release obligation.

## Prepared source packages (upload pending)

- `xray-core-client-only-source.tar.gz` — Xray-core full source snapshot at upstream commit `676eaf66f8f05d4d558ee7a74b4736623d3feeb9`, including its license file.
- `gopher-luar-source.tar.gz` — gopher-luar source snapshot at `v1.0.11`, including its license file.
- `libxray-wrapper-source.tar.gz` — libXray wrapper source at upstream commit `5a0f7d8d1c28b34afb5727b04b26a10f6dbac7e3`, with its license. Generated AAR/JAR binaries, GeoIP/GeoSite data blobs, and Python bytecode caches are excluded.

## Repository files

- `THIRD_PARTY_NOTICES.md` — third-party license notices and scope.
- `MPL-COVERED-SOURCES.md` — MPL source mapping and modified Xray file list.
- `xray-client-licenses.csv`, `libxray-client-licenses.csv`, `gomobile-tool-licenses.csv` — dependency inventories; rows are module, immutable license URL, SPDX identifier.
- `client-only-patch-summary.json` — exact patch metadata. The patch file is prepared locally; upload is pending.
- `SHA256SUMS` — hashes for prepared archives and metadata. Archive hashes are supplied so uploaded packages can be checked.

## Important

MPL-2.0 is file-level copyleft. Covered source files and modifications must be made available to recipients under the license terms. The inclusion of third-party source does not relicense proprietary Vasle application code. This repository is a technical compliance aid, not legal advice or legal approval. The distribution gate remains closed pending human legal review of the exact shipped binary, dependencies, notices, and source offer.

## Pinned upstream references

- Xray-core: https://github.com/XTLS/Xray-core/tree/676eaf66f8f05d4d558ee7a74b4736623d3feeb9
- libXray: https://github.com/XTLS/libXray/tree/5a0f7d8d1c28b34afb5727b04b26a10f6dbac7e3
- gopher-luar: https://github.com/layeh/gopher-luar/tree/v1.0.11
