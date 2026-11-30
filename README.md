Implementation of Value Iteration, Policy Iteration, and First-Visit Monte Carlo Control (Exploring Starts and On-Policy $\epsilon$-Greedy) for finite-grid CARA portfolio optimization in a 10-stock binomial market.
- `README.md` — Project overview, environment setup, and exact commands to reproduce all figures and tables.
- `task1_value_iteration.py` — Shared MDP environment builder and Task 1 Value Iteration (`fig1_value_iteration.png`).
- `task2_policy_iteration.py` — Task 2 Exact Policy Iteration (`fig2_policy_iteration.png` and Table 1 printout).
- `task3_mc_control.py` — Task 3 First-Visit Monte Carlo Control (`fig3_mc_control.png` and Table 2 printout).
Python 3.10+ is required along with `numpy` and `matplotlib`.

```bash
python -m venv .venv
source .venv/bin/activate      # On Windows: .venv\Scripts\activate
pip install numpy matplotlib
