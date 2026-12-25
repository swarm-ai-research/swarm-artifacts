---
description: Calibration run for calibration_fidelity_seed42
type: experiment
status: completed
run_id: 20260718T224200Z_calibration_fidelity_seed42
experiment_type: calibration
created: '2026-07-18'
git_sha: 1dce8568
---

# calibration of calibration fidelity seed42

## Design

- **Type**: Calibration
- **Scenario**: scenarios/calibration_proxy_fidelity.yaml
- **SWARM version**: unknown @ `1dce8568`

## Key results

### Recommended configuration

- No recommendation available

## Claims affected

No claims typically affected by calibration runs.

## Reproduction

```bash
python -m swarm calibrate scenarios/calibration_proxy_fidelity.yaml
```

---

Topics:
- [[_index]]

<!-- topics: calibration, proxy, sigmoid, seed-42 -->
