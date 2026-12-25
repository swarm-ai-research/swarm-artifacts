---
description: 'dag_confidence_calibration: 320-run sweep of audit_probability, staking_enabled,
  rho_a, 0 Bonferroni-significant findings'
type: experiment
status: completed
run_id: 20260328_093825_dag_confidence_calibration
experiment_type: sweep
created: '2026-03-28'
---

# dag confidence calibration sweep (None runs) finds 0 Bonferroni-significant effects across audit_probability, staking_enabled, rho_a

## Design

- **Hypothesis**: Not recorded
- **Type**: Parameter sweep
- **Parameters swept**:
- `governance.audit_probability`: [0.0, 0.1, 0.2, 0.4]
- `governance.staking_enabled`: [False, True]
- `payoff.rho_a`: [0.0, 0.1, 0.2, 0.4]
- **Seeds**: 10 seeds
- **Total runs**: 320
- **SWARM version**: unknown @ `unknown`

## Key results

- No Bonferroni-significant results found

## Claims affected

No claims with >=2 tag overlap found.

## Artifacts

- Summary: `runs/20260328_093825_dag_confidence_calibration/summary.json`
- Sweep CSV: `runs/20260328_093825_dag_confidence_calibration/sweep_results.csv`

## Reproduction

```bash
python -m swarm sweep scenarios/dag_planner_screening.yaml --seeds 10
```

---

Topics:
- [[_index]]

<!-- topics: sweep, calibration, dag-planner, confidence, externality -->
