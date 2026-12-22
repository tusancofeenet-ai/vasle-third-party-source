# Third-party notices

Vasle's Android client-only Xray proof build incorporates third-party software. Applicable upstream license texts and corresponding source snapshots are included in the published repository-root package `vasle-third-party-source-package.zip`. The package's SHA-256 was independently checked after downloading it from the public repository. The dependency inventories in this repository map the identified components and their license references.

## Mozilla Public License 2.0 (MPL-2.0)

The identified MPL-2.0 components include:
- `github.com/xtls/xray-core` — Xray-core, pinned to `676eaf66f8f05d4d558ee7a74b4736623d3feeb9` for the patched client-only source snapshot.
- `layeh.com/gopher-luar` — pinned to `v1.0.11`.

MPL-2.0 is a file-level copyleft license. Rights and source-availability obligations apply to covered source files and modifications under the license. The corresponding-source packages are `xray-core-client-only-source.tar.gz` and `gopher-luar-source.tar.gz`, both contained inside `vasle-third-party-source-package.zip`. The corresponding patch, `xray-client-only.patch`, is also included in that ZIP.

## Other licenses

The CI dependency inventories identify additional components under MIT, Apache-2.0, BSD-family, and other SPDX licenses. Consult the corresponding upstream license URLs in the CSV inventories and source packages. These notices do not replace the license texts or impose a single license on the entire Vasle application.

## Proprietary application code

This repository intentionally contains no proprietary Vasle application source. The inclusion of third-party source under its respective license does not relicense separate Vasle application code.

## No legal clearance claim

This notice package is a technical compliance aid, not legal advice or a legal opinion. Publication and checksum verification do not constitute legal clearance. Distribution remains subject to review of the exact shipped binary, dependency set, notices, and source offer by qualified counsel.
