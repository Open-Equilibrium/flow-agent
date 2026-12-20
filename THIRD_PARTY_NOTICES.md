# Third-Party Notices

Flow Agent's files remain licensed under `AGPL-3.0-only` unless otherwise stated. Third-party material retains its own license.

## AWS-LC

- Purpose: the C cryptography library under rustls's aws-lc-rs provider, which every TLS connection of Flow Agent uses; vendored as C in `aws-lc-sys` 0.47.0 (AWS-LC 5.12.0) and compiled into the Rust binaries.
- License: ISC, Apache-2.0, MIT and BSD-3-Clause by component, with public-domain (CC0) reference code; `aws-lc/LICENSE` says which component carries which license.
- License text: `aws-lc/LICENSE` in the `aws-lc-sys` 0.47.0 crate.
- Copyright notice: `Copyright Amazon.com, Inc. or its affiliates`; `Copyright (c) 2014-2024 Google Inc.`; `Copyright (c) 2025-2026 Google Inc.`; `Copyright (c) 1998-2011 The OpenSSL Project`; `Copyright (c) 1995-1998 Eric Young`; `Copyright (c) The mlkem-native project authors`; `Copyright (c) The mldsa-native project authors`; `Copyright (c) 2015-2020 the fiat-crypto authors`; `Copyright (C) 2017 - 2025, Stephan Mueller`.
- Upstream/source: `aws/aws-lc-rs` v1.19.0 (`aws-lc-sys` 0.47.0), and `aws/aws-lc` v5.12.0, the AWS-LC release it vendors.
