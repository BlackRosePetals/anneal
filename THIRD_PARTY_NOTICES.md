<!-- Copyright 2026 The Fuchsia Authors

Licensed under a BSD-style license <LICENSE-BSD>, Apache License, Version 2.0
<LICENSE-APACHE or https://www.apache.org/licenses/LICENSE-2.0>, or the MIT
license <LICENSE-MIT or https://opensource.org/licenses/MIT>, at your option.
This file may not be copied, modified, or distributed except according to
those terms. -->

# Third-Party Notices

This repository contains third-party software components under their original
open source licenses, as well as lockfiles referencing unvendored build and
toolchain dependencies fetched at build time.

## Vendored In-Tree Components

### `vendor/lean-miri/` (`lean-miri`)

- **Upstream repository:** `https://github.com/proofs-rs/lean-miri.git`
- **Pinned upstream commit:** `c92d1d9754c9dd585b6b9d6949ae67e5e4665d6a`
- **Original author / contributors:** Yuichi Nishiwaki and the `lean-miri`
  contributors
- **License:** Dual-licensed under Apache License, Version 2.0
  ([`vendor/lean-miri/LICENSE-APACHE`](vendor/lean-miri/LICENSE-APACHE)) or MIT
  License ([`vendor/lean-miri/LICENSE-MIT`](vendor/lean-miri/LICENSE-MIT)), at
  your option
- **Modifications and pin integrity:** 13 local compatibility and
  audit-support patches are recorded alongside SHA-256 digests in
  [`vendor/lean-miri/UPSTREAM_PIN.json`](vendor/lean-miri/UPSTREAM_PIN.json).
  `anneal-audit` cryptographically verifies the contents of `vendor/lean-miri/`
  against `UPSTREAM_PIN.json`, so upstream license files and source layout
  inside `vendor/lean-miri/` are preserved verbatim.
- **Provenance lock:**
  [`vendor/lean-miri/upstream/source-lock.json`](vendor/lean-miri/upstream/source-lock.json)
  (documented in
  [`docs/trust/lean-miri-provenance.md`](docs/trust/lean-miri-provenance.md)) records
  metadata and hashes for upstream reference revisions of
  `https://github.com/rust-lang/miri`
  (`7fa591d7d4dd9af8154becbc8332f8096f8323b1`),
  `https://github.com/rust-lang/rust`
  (`8144389c895da997dbdecaa635e41d6a50be6ffd`),
  `https://github.com/rust-lang/rustc_apfloat` (`0.2.3+llvm-462a31f5a5ab`,
  `eeaacad81247af65d4043cb3e32d023a652d7951`), and
  `https://github.com/RustCrypto/block-ciphers` `aes` (`0.9.3`,
  `c1534361e7549e29a16c3505f45a04c92d26b62a`). Those upstream Rust/Miri/crate
  source trees are **not** vendored into this repository; only the provenance
  lockfiles and Lean 4 formalization under `vendor/lean-miri/` are included.

## Unvendored Package & Toolchain Dependencies

Build, verification, and toolchain dependencies declared in `Cargo.toml` /
`Cargo.lock` (Rust crates) and `flake.nix` / `flake.lock` (Nixpkgs, Rust
nightly `2026-05-31`, Lean 4 `v4.34.1`, `bubblewrap`) are resolved and fetched by
Cargo or Nix when building and are not committed to this repository.
