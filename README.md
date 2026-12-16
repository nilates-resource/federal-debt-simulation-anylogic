# Federal Debt Simulation Model (AnyLogic)

A system dynamics stock-and-flow model built in **AnyLogic** to simulate federal debt dynamics over time, compare interest rate scenarios, and evaluate modeling assumptions.

## Repository Structure
- `model/FederalDebtModel.alp` — AnyLogic stock-and-flow and scenario comparison model
- `report/federal-debt-simulation-analysis.docx` — Analysis report covering the reinforcing feedback loop, interest rate sensitivity (7% vs. 3.5%), and model limitations
- `assets/` — Optional screenshots of the model diagram, time plot, and comparison experiments
- `README.md` — Project overview and structure

## Model Structure
- **Stock:** `federalDebt` (initial value: `2.5e12` USD)
- **Flow:** `netFederalDeficit` (`totalGovernmentExpenses - governmentRevenue`)
- **Auxiliaries & Parameter:** `governmentRevenue`, `otherGovernmentExpenses`, `interestPayments`, `totalGovernmentExpenses`, `interestRate` (default: `0.07`)
- **Feedback Loop:** *Debt / interest* (`R`)
- **Experiments:** `Simulation`, `CompareInterestRates`, `CompleteInterestRates`

## Key Takeaways
- Even with constant revenue and non-interest expenses, interest payments compound on existing debt and form a reinforcing (`R`) feedback loop.
- Lowering `interestRate` from `7%` to `3.5%` slows down debt accumulation, though total debt still increases while expenses exceed revenue.
- The model assumes constant fiscal parameters over a 42-year horizon and excludes policy interventions, inflation, and economic growth, so simulation outputs represent theoretical projections rather than observed data.

## Tools
- AnyLogic (System Dynamics / Stock & Flow)
