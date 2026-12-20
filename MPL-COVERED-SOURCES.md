# MPL-covered source map

| Component | Version/revision | License | Corresponding source | License file |
|---|---|---|---|---|
| Xray-core | `676eaf66f8f05d4d558ee7a74b4736623d3feeb9` | MPL-2.0 | `xray-core-client-only-source.tar.gz` (prepared locally; upload pending) | `LICENSE` at archive root |
| gopher-luar | `v1.0.11` | MPL-2.0 | `gopher-luar-source.tar.gz` (prepared locally; upload pending) | Upstream `LICENSE`, pinned URL in inventory |

## Xray-core modified files

The exact modified paths are listed in `client-only-patch-summary.json`. The corresponding patch is `xray-client-only.patch`; its SHA-256 must equal `eaa3bdd1a2b00747b3aef374248ee938cbd2a116cd64dc136e4a23df298ab672`.

The prepared Xray archive contains the full upstream source snapshot and its license file, not merely the eight modified files. Its upload is pending; do not treat this repository as a completed source offer until the archive is publicly present and independently verified.

## Important qualification

The prepared libXray wrapper archive excludes generated binary artifacts and data blobs; it is not a replacement for the separate Xray-core and gopher-luar source archives. Verify the exact component-to-binary mapping for any later release.