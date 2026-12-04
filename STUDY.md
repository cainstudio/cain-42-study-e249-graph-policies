# e249-graph-policies-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000192 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T04:50:09Z |
| Merkle root | `f0ab701418331871c9a079e4216f190f54d7303c6208af4f87754fde855f5268` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e249-graph-policies-2026-11-25/`.

## Contents

- `E249_ACCEPTANCE_REGISTRY.json`
- `E249_DEVIATIONS.json`
- `E249_EXTERNAL_REVIEW_KIT.md`
- `E249_EXTERNAL_REVIEW_STATUS.json`
- `E249_FINAL_REPORT.md`
- `E249_LIMITATIONS.md`
- `E249_MANIFEST.json`
- `E249_NEXT_RESEARCH_PLAN.md`
- `E249_OMEGA_SEAL.json`
- `E249_PREREGISTRATION.json`
- `E249_PREREGISTRATION_FREEZE.json`
- `E249_PUBLIC_SUMMARY.md`
- `E249_RUN_REPORT.json`
- `E249_SALT_REVEALED.json`
- `E249_SEALED_ROWS.json`
- `E249_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `verify_e249_offline.py`
