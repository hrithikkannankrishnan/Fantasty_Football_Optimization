# Fantasty_Football_Optimization
Developed an advanced optimization system using integer linear programming to maximize Fantasy Premier League points under official game constraints. Built a comprehensive end-to-end solution that combines predictive modeling with mathematical optimization.
Based on the notebook, here's a professional LinkedIn project description:

**Key Technical Components:**
- Implemented multi-objective integer programming models using Gurobi to optimize squad selection, transfers, captaincy decisions, and chip usage (Wildcard, Triple Captain, Bench Boost) across a 10-gameweek horizon
- Engineered expected points (xP) forecasts using ensemble machine learning methods (Linear Regression, Random Forest) trained on historical player performance data
- Designed constraint systems enforcing FPL rules: budget limits (£100M), formation requirements (2 GK, 5 DEF, 5 MID, 3 FWD), maximum 3 players per team, and transfer penalties
- Optimized week-by-week decision variables for squad composition, starting XI selection, captaincy, and strategic chip deployment

**Results:**
- Achieved significant outperformance against top 10k average benchmark across the optimization period
- Generated cumulative performance visualizations tracking squad performance vs. elite player benchmarks
- Automated transfer strategy that balances immediate point gains with long-term squad value

**Technologies:** Python (Pandas, NumPy), Gurobi Optimizer, Scikit-learn, Matplotlib/Seaborn, Integer Programming, Constraint Optimization

---
