<!-- SPDX-FileCopyrightText: 2026 The TotalDrop Contributors -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `totaldrop-formal` — Isolated Targets & Sub-Platform Units

Every packaging or verification target in **`totaldrop-app/totaldrop-formal`** follows
[ADR 0020](https://github.com/totaldrop-app/totaldrop-core/blob/main/docs/decisions/0020-modular-subplatform-matrix.md):

- Deterministic builds pinned with `SOURCE_DATE_EPOCH`.
- Isolated per-format × per-CPU/ABI recipe directories so failures or dependencies never bleed across sibling architectures.
- Verified checksums (`SHA256SUMS`) and keyless Sigstore build provenance (`*.sigstore.json`) generated strictly in GitHub Actions.

| Target / Unit | Status | Verification Contract |
| :--- | :--- | :--- |
| `formal/ghost-ring-privacy.spthy` | Planned / Bootstrap | Isolated build, `SHA256SUMS`, Sigstore provenance |
| `formal/ghost-ring-log.spthy` | Planned / Bootstrap | Isolated build, `SHA256SUMS`, Sigstore provenance |
| `formal/ghost-ring-recovery.spthy` | Planned / Bootstrap | Isolated build, `SHA256SUMS`, Sigstore provenance |
| `formal/ghost-ring-strictmode.spthy` | Planned / Bootstrap | Isolated build, `SHA256SUMS`, Sigstore provenance |
| `formal/ghost-ring-freshness.spthy` | Planned / Bootstrap | Isolated build, `SHA256SUMS`, Sigstore provenance |
| `formal/ghost-ring-chain.spthy` | Planned / Bootstrap | Isolated build, `SHA256SUMS`, Sigstore provenance |
