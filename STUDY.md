# ksr28-persistent-governed-memory-rsi-2026-12-02

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Persistent governed-memory RSI across four missions, each in a fresh OS process.

| | |
|---|---|
| OMEGA seal | OMEGA-000001661 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-02T23:07:44Z |
| Merkle root | `8449f6e66fc699ba096979d8908f400eeecd064a592acb5b3c22437850dea828` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PERSISTENT_GOVERNED_MEMORY_RSI_PARTIAL** |
| Files | 13 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr28-persistent-governed-memory-rsi-2026-12-02/`.

## Contents

- `KSR28_DEVIATIONS.json`
- `KSR28_FREEZE.json`
- `KSR28_GATES.json`
- `KSR28_PILOT.json`
- `KSR28_PREREGISTRATION.json`
- `KSR28_REPORT.json`
- `KSR28_REPORT.md`
- `KSR28_RESULTS.json`
- `KSR28_TAMPER.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `SIGNATURE.json`
- `verify_ksr28_offline.py`
