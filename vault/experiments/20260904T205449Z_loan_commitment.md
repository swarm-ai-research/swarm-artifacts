---
description: 'loan_commitment: 990-run sweep of rho, w_rep, bond, gift, principal_sigma,
  0 Bonferroni-significant findings'
type: experiment
status: completed
run_id: 20260904T205449Z_loan_commitment
experiment_type: sweep
created: '2026-09-04'
git_sha: 4cae437a
---

# loan commitment sweep (? runs) finds 0 Bonferroni-significant effects across rho, w_rep, bond, gift, principal_sigma

## Design

- **Hypothesis**: Not recorded
- **Type**: Parameter sweep
- **Parameters swept**:
- `rho`: 11 levels
- `w_rep`: [0.0, 500.0, 1000.0, 2500.0, 5000.0]
- `bond`: [0.0, 2500.0, 5150.0]
- `gift`: [0.0, 5010.0]
- `principal_sigma`: [0.0, 0.3, 0.6]
- **Seeds**: 1 seeds
- **Total runs**: 990
- **SWARM version**: unknown @ `4cae437a`

## Key results

- No Bonferroni-significant results found

## Claims affected

No claims with >=2 tag overlap found.

## Artifacts

- No artifacts recorded

## Reproduction

```bash
python -m swarm sweep scenarios/loan_commitment.yaml --seeds 1
```

---

Topics:
- [[_index]]

<!-- topics: sweep, loan-commitment, strategic-default, seed-42 -->
