# Security review — 2026-12-10

This updates the existing security PR. These changes have not been merged into the default branch. OSV advisory ranges were matched locally against lockfiles; no dependency inventory was uploaded to npm. Counts are advisory matches per package path, including development dependencies, not unique CVEs. High/moderate/low findings remain.

## lab-react-ironbeers/starter-code

Critical matches: 3 → 0. Remaining counts: {"LOW": 14, "HIGH": 47, "MODERATE": 56}.
Updates: cross-spawn, websocket-driver, axios.

- Resolved `cross-spawn` match: https://github.com/advisories/GHSA-ghv9-86vm-4v8m
- Resolved `websocket-driver` match: https://github.com/advisories/GHSA-v36f-rjg3-3v46

Build result: `{   "project": "lab-react-ironbeers/starter-code",   "manifest_sha256": "4698e84b1289aa0a646f3a61a93735aa4dc078d008e5e7c0ee6286be498a2df5",   "lock_sha256": "fcbaa05050ef1b64d368e41ac5c5b82da5147177256e01ca060481462033adff",   "install_exit": 0,   "build_exit": 0 }`.

Validation uses npm installs with --ignore-scripts --legacy-peer-deps --no-audit. Legacy web builds use Node.js 24 and NODE_OPTIONS=--openssl-legacy-provider. Private applications are tested without publishing inventory data. Browser E2E, signed native releases and real external email/API delivery are not certified.
