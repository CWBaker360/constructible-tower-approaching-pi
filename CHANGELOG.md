# Changelog

## Repository maintenance — 2026-11-30 (no manuscript, result or licence changes)

- Removed the committed Python bytecode under `scripts/__pycache__/` and added `.gitignore` (bytecode, LaTeX build artefacts, OS files). The previous manifest listed a `.gitignore` that had never been committed.
- Added `.gitattributes` (`* -text`) so checkouts reproduce the committed bytes on every platform, matching the policy of `nseries-lean-verification`.
- Preserved the previous `SHA256SUMS.txt` unchanged as `SHA256SUMS_historical_pre-2026-11-30.txt`. Generated a new active `SHA256SUMS.txt` over every tracked file except itself, hashing committed (index) bytes with `nseries-lean-verification/tools/make_sha256sums.py` (run unchanged).
- Moved the superseded v1.2 manuscript (`constructible_tower_approaching_pi.tex/.pdf`) unchanged from `paper/` to `archive/v1.2/` and updated the README links. The current paper (v1.3, Zenodo 10.5281/zenodo.24109048) is unchanged.
- Replaced `output/verification_console.txt`, which contained 11 lines of an unrelated tool traceback, with a fresh run of `python scripts/verify_constructible_tower.py` (exit 0). The fresh output is identical to the previous file apart from those 11 lines.

## Zenodo deposit — 2026-11-10

- Author confirmed publication of v1.3 on Zenodo: https://doi.org/10.5281/zenodo.24109048.
- The five-page v1.3 PDF and accompanying reproducibility ZIP were deposited.
- Local 650-digit numerical audit, rebuild/text comparison, and nine-file ZIP
  SHA-256 verification passed before the deposit.
- Citation and README metadata updated without changing the original manuscript,
  PDF, verification code, or archived scientific outputs.


## v1.3 — 2026-10-24

- Replaced the repository manuscript source and PDF with the reviewed v1.3 files.
- Sharpened the digit-growth asymptotic with the constant and inverse-level term; added a numerical residual table and AI-assistance disclosure.
- Preserved the prior repository state under the `pre-v1.3-backup` tag.
- Release checksum manifest regeneration and source-to-PDF build verification are pending.

## revised-preprint-v1 — 2026-05-24

- Reconstructed the missing LaTeX source from the surviving four-page PDF.
- Preserved the constructibility theorem and transparent extrapolation tableau.
- Added the interpolation interpretation of the diagonal.
- Derived the leading diagonal error explicitly.
- Corrected the digit-growth limit from 2 log10(2) to log10(2).
- Corrected the asymptotic remainder to include 2 i log10(i).
- Added a 650-digit verification script, CSV ledger, summaries, and checksums.
- Retained the original concept PDF in `docs/` for provenance.
