# Implied Volatility Surface

Your task is to build an implied volatility surface from real option market prices. You will solve for implied volatility on every quoted option, clean the data, fit a smooth smile model to each expiry, check the surface for arbitrage, and visualise it. The fitting and analysis are done in Python. The implied volatility solver is also added to the C# Option Pricing Library.

The purpose of this project is to show that you understand how options are actually quoted and traded. Black-Scholes assumes one volatility, but the market prices a different volatility for every strike and expiry. Turning noisy quotes into a clean, arbitrage-free surface is a core job on every derivatives desk.

The project is scoped to be completed alongside normal work commitments. We are not looking for a production surface system. We are looking for a robust solver, careful data cleaning, a well-fitted model and honest arbitrage checks.

## Key Features

### 1. Option Data

- Load an option chain for one underlying with several expiries. JSE options data is hard to get for free, so use a liquid US underlying (for example SPY, through `yfinance`) or a vendor's sample file. Document the source and the snapshot time.
- Capture for each option: expiry, strike, type, bid, ask, last price, volume and open interest.
- Save the raw snapshot to a file, so every result can be reproduced from the same data.

### 2. Data Cleaning

Apply documented filters, for example:

- Drop options with a zero bid, or a bid above the ask.
- Drop options with very wide spreads relative to their mid price.
- Drop options with prices below intrinsic value.
- Use out-of-the-money options only (puts below the forward, calls above), since these are the most liquid.
- Drop expiries that are very short (for example under 7 days).

Report how many options each filter removed.

### 3. Forward and Discount Rate

- For each expiry, infer the forward price and discount factor from put-call parity on near-the-money strikes: C − P = DF × (F − K). Regress C − P on K.
- Use the implied forward rather than spot plus an assumed dividend yield, and explain why.

### 4. Implied Volatility Solver

Solve Black-Scholes for σ given a market price:

- Use Newton-Raphson with vega, starting from a sensible initial guess (for example the Brenner-Subrahmanyam approximation).
- Fall back to bisection or Brent's method when vega is too small or Newton leaves the valid range.
- Return a clear failure when no volatility can produce the price (for example, a price below intrinsic).
- Implement it in Python, and also in the C# Option Pricing Library, with the same test cases in both.
- Optional: Jäckel's *Let's Be Rational* algorithm for machine-precision accuracy in very few iterations.

### 5. Smile Fitting (SVI)

Fit Gatheral's SVI model to each expiry in terms of total implied variance, w = σ²T, and log-moneyness, k = ln(K/F):

    w(k) = a + b × [ ρ(k − m) + √((k − m)² + s²) ]

- Calibrate the five parameters (a, b, ρ, m, s) by weighted least squares. Weight by vega or by the inverse of the bid-ask spread, and explain the choice.
- Enforce the parameter constraints: b ≥ 0, |ρ| < 1, s > 0, and a + b × s × √(1 − ρ²) ≥ 0.
- Use good starting values and bounded optimisation, and report the fit error per expiry.

### 6. Arbitrage Checks

A surface that allows arbitrage gives wrong prices for other instruments. Check for both kinds:

- **Butterfly (strike) arbitrage:** the implied probability density must not be negative. For SVI, check Durrleman's condition g(k) ≥ 0 across a grid of strikes.
- **Calendar (time) arbitrage:** total variance must not decrease with expiry at any fixed log-moneyness.

Report every violation with its location, rather than silently ignoring it.

### 7. Building the Surface

- Interpolate between expiries in total variance, which helps prevent calendar arbitrage.
- Provide a function that returns the implied volatility for any strike and expiry inside the data range.
- Define and document the behaviour outside the data range (flat extrapolation, or refuse to extrapolate).

### 8. Analysis and Visualisation

Produce:

- The market implied volatilities with the fitted SVI curve for each expiry
- A 3D surface plot (strike or moneyness, expiry, volatility)
- The ATM volatility term structure
- Skew per expiry (for example, the 25-delta risk reversal, or the slope at the money)
- A short written interpretation, for example why equity index skew slopes down

### 9. Re-pricing Check

- Re-price every cleaned option using its surface volatility, and report the pricing errors.
- Report what share of options re-price inside their bid-ask spread.

### 10. Input Validation

- Prices, strikes and expiries are positive and finite.
- The solver rejects prices outside the no-arbitrage bounds, with a clear reason.
- A fitting failure for one expiry is reported and doesn't stop the others.

## Scope Assumptions

- One underlying and one snapshot are enough. Time-series of surfaces is optional.
- European-style options are assumed. If the chosen underlying has American options, document the impact and use out-of-the-money options to reduce it.
- No live data feed.
- Local volatility and stochastic volatility models are optional.

## Review Criteria

### GitHub Submission

- One repository for the Python project, with the C# solver added to the Option Pricing Library through its own pull request.
- `.gitignore` is present. A small sample snapshot may be committed for the tests. Large data files are not.
- Commits follow the Git standards at the end of this file.
- `main` runs end to end from the sample data.

### Documentation

- A methodology page covering cleaning, the forward inference, the solver, SVI and the arbitrage conditions, with formulas.
- The fit results per expiry, the arbitrage-check results and the re-pricing errors.
- An honest section on limitations: data quality, American exercise, and the snapshot time.

### Solution Structure

    vol-surface/
    ├── src/vol_surface/
    │   ├── data.py           loading and snapshots
    │   ├── cleaning.py       filters
    │   ├── forwards.py       put-call parity forwards and discount factors
    │   ├── implied_vol.py    solver
    │   ├── svi.py            SVI model and calibration
    │   ├── arbitrage.py      butterfly and calendar checks
    │   └── surface.py        interpolation and queries
    ├── notebooks/            analysis and charts
    ├── tests/
    ├── data/sample/          small snapshot used by the tests
    └── docs/

### SOLID and Design

- The smile model sits behind an interface, so another parameterisation (SSVI, or a spline) can be added without changing the surface or the arbitrage checks.
- The data source sits behind an interface, so a vendor file can replace `yfinance`.
- Cleaning filters are separate composable steps, each reporting what it removed.

### Unit Tests

At a minimum, test:

- The solver recovers a known volatility from a Black-Scholes price, across deep in, at and out of the money and short and long expiries (round-trip to within 1e-8)
- The solver rejects prices below intrinsic or above the upper bound
- The fallback is used when vega is tiny
- The put-call parity regression recovers a known forward from synthetic prices
- SVI calibration recovers known parameters from a synthetic smile
- The arbitrage checks flag a deliberately arbitrageable smile and pass a clean one
- Each cleaning filter on a small hand-made chain
- Python and C# solvers agree on shared test cases

## Technical Expectations

- Python 3.11+ with NumPy, SciPy, pandas and matplotlib or Plotly
- Type hints, checked with mypy
- pytest with coverage, and ruff for linting
- The C# solver in the Option Pricing Library with xUnit tests
- GitHub Actions CI
- A README with setup and run steps

## Optional Enhancements

- SSVI (surface SVI) fitted across all expiries at once, with its no-arbitrage conditions
- Dupire local volatility derived from the surface
- Heston calibration compared with SVI
- A time series of daily surfaces, with how skew and the term structure moved
- An interactive Plotly or Dash dashboard
- Expose the surface through the Pricing Service API

## README Must Cover

- The data source and snapshot
- How to run the full pipeline from the sample data
- How to run the tests
- The results and charts
- Assumptions and limitations

## Suggested Build Order

Each step is one branch and one pull request.

1. `chore/project-setup`: package structure, CI, README skeleton
2. `feat/option-chain-loader`: loading and snapshots
3. `feat/data-cleaning`: documented filters with counts
4. `feat/implied-forwards`: put-call parity forwards
5. `feat/implied-vol-solver`: Newton with bracketing fallback
6. `feat/cs-implied-vol-solver`: the C# solver (in the Option Pricing Library repo)
7. `feat/svi-calibration`: SVI fit per expiry
8. `feat/arbitrage-checks`: butterfly and calendar checks
9. `feat/surface-interpolation`: total variance interpolation and queries
10. `docs/analysis-notebook`: charts, re-pricing check and interpretation

## Summary

A successful project turns messy market quotes into a smooth, arbitrage-free surface, and is honest about the data. A robust solver, transparent cleaning and clearly reported arbitrage checks matter more than a sophisticated model.

---

# Git history and commit standards

Follow these when drafting commit messages, branch names and PR descriptions.

## Who commits

Claude never commits, stages, pushes or opens PRs. The user does that. When asked, Claude drafts the commit message and PR description, and the user uses them.

## Branching

- Every change gets its own branch cut from `development`. Never work directly on `development`, `staging` or `main`.
- Branch names are `<type>/<kebab-case-summary>`, using the same types as commits: `feat/svi-calibration`, `fix/solver-deep-otm`, `chore/readme-ci`.
- Notebook and chart-only work is prefixed `nb-` (`docs/nb-skew-term-structure`). Library work has no prefix.
- Check `git branch --show-current` and `git status` before starting work.
- One feature or fix per branch, merged by pull request into `development`.

## Commit messages

Conventional Commits, with one commit per branch for most work.

    <type>[(scope)]: <summary>

- **Types in use:** `feat`, `fix`, `chore`, `test`, `docs`.
- **Scope** is optional. The only scope in use is `nb`, for notebook-only changes: `docs(nb): chart the ATM volatility term structure`. Leave it off for library changes.
- **Summary:** imperative mood, lowercase after the colon, no trailing full stop. Describe the outcome, not the files touched. Aim for 72 characters or fewer, and don't let it get truncated.
  - Good: `feat: fit an SVI smile to each expiry with weighted least squares`
  - Good: `fix: fall back to bisection when vega is too small for Newton`
  - Avoid: a leading space, or an ellipsis from a cut-off subject.
- **Body:** usually omitted. Add one when a change alters fitted parameters or filter counts, and give the before and after figures.
- Clear notebook outputs before committing, unless the outputs are the deliverable.

## Pull requests

- Merge with a merge commit (`Merge pull request #N from <owner>/<branch>`), so history stays one commit per branch plus its merge. Don't squash or rebase merged branches.
- The PR title is the commit summary.
- For anything larger than a small fix, the description has these sections:
  - **Summary:** what and why, in a few sentences.
  - **Changes:** grouped bullets.
  - **Tests:** what was added, and the pass count.
  - **Fit impact:** changes to fit errors, arbitrage violations or re-pricing errors, before and after.
  - **How to verify:** the commands to run, and the charts to look at.
  - **Notes:** caveats, what wasn't tested, and decisions the reviewer should know about.
- Be honest in Notes. Say which expiries fitted poorly, or where arbitrage remains.

## Tags

- Tag each milestone with semantic versioning on `main`: `v0.1.0` (clean data and implied vols), `v0.2.0` (SVI fits), `v1.0.0` (arbitrage-checked surface and analysis).

## History hygiene

- Don't commit secrets, API keys, `.env` files, large data files or build output. `.gitignore` must stay in place.
- Don't rewrite history on shared branches.
- `main` must always run. CI (`.github/workflows/ci.yml`) lints, type-checks and tests on every push and PR.
