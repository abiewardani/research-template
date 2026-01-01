# Experiment 01: Baseline Performance

## Hypothesis
H1: OR-Tools is slower than desired for 500 stops.

## Setup
- **Hardware**: MacBook Pro M1 Max
- **Dataset**: `data/sample_500_stops.json` (Anonymized customer data)
- **Constraint**: Vehicle Capacity = 100 units.

## Procedure
1. Run `python scripts/solve_ortools.py --input data/sample_500_stops.json`
2. Measure "Time to First Solution" and "Time to Convergence".
3. Record Total Distance (km).

## Observations
- OR-Tools found initial solution in 45s.
- Converged to "optimal" in 3m 20s.
- Total distance: 450km.

## Result
- [x] Confirmed (It is slow, > 3 mins for convergence)
