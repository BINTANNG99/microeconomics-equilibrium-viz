# Microeconomics Equilibrium Analysis
Python notebook for exploring linear supply and demand, equilibrium shifts, opportunity cost, elasticity, and consumer and producer surplus.

## Project status
> **BROKEN — refactoring required**
The current notebook cannot be executed successfully from top to bottom. It is kept in this repository as the original work that still needs repair.
The confirmed issues are:
- `supply_linear()` is indented inside `demand_linear()` after a `return`statement, so it is unreachable.
- The body of `supply_linear()` is incomplete.
- The `P_values` list is incomplete and mixed with the code for Question 2.
- `solve_equilibrium()` is called several times but is not defined.
- Most of the analysis is accidentally nested inside the malformed supply function.
- Some mathematical symbols and arrows have mojibake/encoding damage, such as `Î”`, `â†’`, and `â‰ˆ`.
- The notebook has no recorded successful execution output.
Until these problems are fixed, figures and numerical results produced from the notebook should not be treated as reproducible results.

## Topics covered
The intended analysis includes:
1. Linear demand and supply functions.
2. Market equilibrium price and quantity.
3. Demand and supply shifts caused by demand growth, technology, and input costs.
4. Opportunity-cost calculations.
5. Price and income elasticity concepts.
6. Consumer surplus, producer surplus, and total market surplus.

## Repository structure
```text
├── .github/
│   └── workflows/
│       └── notebook-check.yml
├── .gitignore
├── LICENSE
├── README.md
├── requirements.txt
└── equilibrium_analysis.ipynb
```

## Environment setup
Python 3.10 or newer is recommended.
```bash
python -m venv .venv
```
Activate the environment:
```bash
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# macOS/Linux
source .venv/bin/activate
```
Install the dependencies:
```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```
Open the notebook:
```bash
jupyter lab equilibrium_analysis.ipynb
```

## Intended model
The notebook is intended to use the following linear functions:
```text
Demand: Qd = a - bP
Supply: Qs = c + dP
```
At equilibrium, `Qd = Qs`, which gives:
```text
P* = (a - c) / (b + d)
Q* = a - bP*
```
These equations describe the intended implementation only. The currentnotebook still needs to be refactored before they are reproducibly implemented.

## Recommended repair sequence
1. Separate every question into its own Markdown and code cells.
2. Rebuild `demand_linear()` and `supply_linear()` as top-level functions.
3. Implement input validation and `solve_equilibrium()`.
4. Reconstruct the missing Question 1 values.
5. Repair the damaged Unicode characters.
6. Run all cells from a clean kernel.
7. Add assertions for the expected equilibrium results.
8. Commit the executed notebook only after all checks pass.

## Automated check
The GitHub Actions workflow checks whether every notebook code cell is valid
Python syntax. It is expected to fail while the notebook remains broken. After
the refactor, a passing workflow will provide a basic syntax-level verification;
it will not replace validation of the economic assumptions and results.

## License
This project is available under the [MIT License](LICENSE).
