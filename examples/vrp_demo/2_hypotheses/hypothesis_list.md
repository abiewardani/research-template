# Hypotheses

H1:
Statement: Google OR-Tools will provide the highest quality solution (lowest distance) but will be the slowest to compute.
Expected outcome: OR-Tools distance < Vroom distance by 5-10%, but calculation time > 2x.
How to validate: Benchmark on dataset A (500 stops).

H2:
Statement: Vroom (based on mg) is the only solver that can handle the 5-minute constraint for large datasets.
Expected outcome: Vroom solves 2000 stops in < 60s.
How to validate: Benchmark on dataset B (2000 stops).
