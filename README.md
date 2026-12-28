# FairGate — CAIN-42

**Hiring-AI bias audits on the EEOC four-fifths rule, with exact arithmetic.**

**CAIN-42 is an experimental research platform for governed recursive self-improvement (RSI). RSI beyond first-order gains is not shown.**
FairGate is one of the gates. Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Demographic parity difference and disparate impact ratio for automated decision tools — the statistical core of NYC Local Law 144 bias audits. Every number is arithmetic on the records sent; no model, no randomness.

It runs in production on the **San Jose node** of the CAIN-42 cluster. List price: $599/year self-hosted licence.

## Measured on 2026-12-04 — check it yourself in 10 seconds

We started a disposable copy of the **production image** (fresh database, no customer data) and sent it inputs whose right answers we computed independently. Every response is recorded verbatim in `EVAL_RECORD.json`.

| Test | Result |
|---|---|
| Random audits (60–200 applicants per group) | **30** |
| Ratios and adverse-impact flags matching our independent recomputation | **30/30** |
| Largest disparate-impact error vs. our recomputation | **5e-05** (rounding to 4 decimals) |
| Audits flagged for adverse impact | 12 |

FairGate computes the metric; it is not the full legal audit package (independent auditor, publication, notice).

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-fairgate && cd cain-42-fairgate
python3 verify_sjc_products.py EVAL_RECORD.json     # standard library only
```

`verify_sjc_products.py` trusts no number the product reported. It recomputes every expected answer from the recorded inputs with its own code — hashes, fairness ratios, vote tallies, z-tests, cycle detection, trust updates — and ends with `RECORDED SCORECARD MATCHES RECOMPUTATION: True`. The same record covers all eight San Jose products: LeakGuard, CiteGate, DriftGuard, FairGate, QuorumSeal, LiftGate, FlowGate, TrustLedger.

`probe_sjc_products.py` is the exact test client we ran (seed `20261204`). It needs a licensed instance to re-run live.

## Honest status
- Black-box test of one disposable copy on one host, by the CAIN-42 team. Not an independent audit.
- The product's source code is not published (FIRME AI CORPORATION IP). You verify its **behaviour**, not its code.
- The verifier proves the recorded responses agree with independent arithmetic. It cannot prove the record was not edited before publication; the record's SHA-256 is in `SHA256SUMS`, and the full run can be repeated against any licensed instance.
- No paying-customer, certification or third-party claim is made here.
