# e428n-verified-retrieval-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Completeness and integrity are different operators.

| | |
|---|---|
| OMEGA seal | OMEGA-000000598 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T17:08:40Z |
| Merkle root | `3d262fad6bc38b2c99cd62a6c92c1efd2527425b820d56421eefdc269813c456` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **RETRIEVAL_INTEGRITY_AUDIT_SUPPORTED** |
| Files | 19 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e428n-verified-retrieval-2026-11-27/`.

## Contents

- `E428N_ACCEPTANCE_REGISTRY.json`
- `E428N_DEVIATIONS.json`
- `E428N_EXTERNAL_REVIEW_STATUS.json`
- `E428N_FINAL_REPORT.md`
- `E428N_LIMITATIONS.md`
- `E428N_MANIFEST.json`
- `E428N_NEXT_PLAN.md`
- `E428N_OMEGA_SEAL.json`
- `E428N_PREREGISTRATION.json`
- `E428N_PREREGISTRATION_FREEZE.json`
- `E428N_PUBKEY.pem`
- `E428N_PUBLIC_SUMMARY.md`
- `E428N_RUN_REPORT.json`
- `E428N_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e428n_offline.py`
