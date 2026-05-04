# Python Mastery Framework + Exoplanet Detection Project

## Background

- **Starting point:** Comfortable with Python basics (variables, loops, functions). BS in physics, experience in data analytics.
- **Goal:** Data analysis / ML / AI.
- **Time budget:** 6–10 hours/week.
- **Portfolio target:** GitHub portfolio piece in exoplanet detection using Kepler/TESS data.

---

## Part 1 — Mastery Framework

**One-line version:** spend most of your time building things slightly past your current ability, with a thin layer of structured learning and a habit of reading other people's code.

### Weekly time split (6–10 hrs)

- **~60% project work** — building, debugging, getting stuck and unstuck.
- **~25% structured input** — one course or book at a time, focused on what your current project needs.
- **~15% reading and reflection** — other people's code, notes on what clicked.

The biggest mistake is inverting this ratio. 80% courses / 20% projects = learning pandas syntax a dozen times and still being unable to do a real analysis.

### Phases (~6–9 months)

**Phase 1 — Python that holds up under pressure (3–4 weeks).**
Fluent comprehensions, file/JSON handling, classes (just enough to use them), virtual environments, error handling, using a debugger. Build one small useful script.

**Phase 2 — NumPy, pandas, and seeing data (6–8 weeks).**
Wes McKinney's *Python for Data Analysis* (free online) + a real dataset you care about. Goal: load messy data, clean it, group/aggregate, produce 3–4 charts that tell a story. Do this twice.

**Phase 3 — Classical ML with scikit-learn (8–10 weeks).**
Skip deep learning at first. Pick ONE of: Andrew Ng's ML Specialization OR Géron's *Hands-On Machine Learning*. Build two end-to-end projects (one regression, one classification) with proper evaluation, error analysis, and a writeup.

**Phase 4 — Specialize.**
Choose: deep learning (PyTorch + fast.ai or Karpathy's videos), statistics/causal inference, or applied LLM work.

### Habits that compound

- One project at a time, finished before starting another. "Finished" means written up.
- Struggle ~10 minutes before reaching for an LLM/Stack Overflow.
- Keep a one-line lessons file.
- Read one piece of real code per week that's better than yours.

### Anti-patterns

- Course hopping without finishing.
- Tutorial hell — learning without building.
- Only building what tutorials tell you to build.
- Jumping to deep learning before pandas feels automatic.

---

## Part 2 — The Project: Exoplanet Transit Detection

### The pitch

The transit method: a planet passes in front of its star, the star dims by ~0.01%, you see a periodic dip in brightness. NASA's Kepler mission produced light curves for ~200,000 stars, all public. The `lightkurve` Python package makes the data accessible.

The arc — physics → signal processing → ML — tells a great story and plays directly to a physics + data analytics background.

### Honest note on novelty

This project has been done before — notably:

- **Shallue & Vanderburg, 2018** — "Identifying Exoplanets with Deep Learning" (Google/UT Austin). CNN on light curves. Found Kepler-90i and Kepler-80g. Code released as **AstroNet**.
- **ExoMiner** (NASA Ames, ~2021–22) — multi-branch neural net, validated 300+ planets.
- **Astronet-Triage** and follow-ups for TESS.
- `lightkurve` has tutorials that walk through reproducing known transits.

This is fine for a portfolio. Recruiters don't expect novel research; they want to see end-to-end execution with clean code and clear thinking. But it changes the framing:

1. **Pitch it as craft, not discovery.** "Reproducing Shallue & Vanderburg with modern tooling and focus on error analysis" is honest and respectable.
2. **Find a small angle:** TESS instead of Kepler, a specific failure mode (eclipsing binary disambiguation), calibration/uncertainty quantification, or interpretability.
3. **The writeup is where you differentiate.** Most existing GitHub attempts have terrible documentation.

**TODO before starting:** 30-min scan of recent arXiv papers (astro-ph.EP, ML section) and GitHub for "exoplanet CNN" / "TESS classification" to see current state and gaps.

---

## Part 3 — Milestones

### Milestone 0 — Setup (a few hours)

- New repo.
- `uv` or `poetry` for dependency management.
- Pre-commit hooks with `ruff`.
- `notebooks/` for exploration, `src/` for reusable code.
- Install: `lightkurve`, `numpy`, `pandas`, `matplotlib`, `scipy`, `astropy`.
- One-paragraph README stating the goal.

### Milestone 1 — Reproduce a known planet ("hello world")

Pick **Kepler-8b** (well-documented hot Jupiter, obvious signal).

- Download light curve with `lightkurve`.
- Plot raw flux over time.
- Identify transits visually.
- Fold light curve on the known orbital period.
- Fit a simple transit model and recover the planet's radius.

**Deliverable:** clean notebook ending with folded transit plot + derived radius vs published value. Already a respectable portfolio piece.

### Milestone 2 — Find a planet without being told the answer

Take a different confirmed-planet star, pretend you don't know the period.

- Implement (or use `astropy`/`lightkurve`'s) Box Least Squares periodogram.
- Detrend properly — stellar variability and instrumental drift will kill the signal.

**Deliverable:** function `detect_transit(target_id) → (period, depth, duration, confidence)` + notebook showing it on 3–5 confirmed planets.

### Milestone 3 — Classification at scale

Kepler classified thousands of "Threshold Crossing Events" (TCEs) as confirmed planets, candidates, or false positives. Labels public via NASA Exoplanet Archive.

**Two approaches — pick one to start:**

- **Feature-engineered + gradient boosting:** transit depth, duration, period, SNR, odd/even depth difference, secondary eclipse presence. Train XGBoost/LightGBM. More interpretable, faster to iterate. **Start here.**
- **1D CNN on light curves:** what Shallue & Vanderburg did. Sexier, harder, stronger portfolio signal. Do as follow-up.

**Critical:** split train/val/test by **star**, not by TCE. Leakage is sneaky.

**Deliverable:** model with proper splits, precision/recall analysis, confusion matrix, feature importance, AND a writeup of *why* the model gets things wrong. Error analysis is what separates good portfolios from generic ones.

### Milestone 4 — The story (don't skip this)

- README explaining the physics in 3 paragraphs to a non-astronomer.
- Best plot front and center.
- Results summary.
- Links to notebooks.
- Short blog post (Medium, personal site, or long README section) on one interesting finding — a tricky false positive your model caught, or a CNN comparison.

This is the highest-leverage step for a portfolio. Recruiters read writeups, not code.

### Milestone 5 — Optional extensions

- Try the other approach (CNN if you did GBM, or vice versa).
- Apply trained model to TESS data.
- Streamlit app where someone pastes a target ID and sees the prediction.
- Follow-up post on a subtopic (stellar variability detrending, transit timing variations).

---

## Tactical notes

- Don't try to find a *new* planet on the first pass. Confirmed planets are ground truth.
- Read **Shallue & Vanderburg 2018** after Milestone 1 — makes more sense once you've touched the data.
- Commit small and often, with real commit messages. Git history is part of the portfolio.
- When stuck (especially around detrending and cross-validation), write a note. Those become blog material.

---

## Key references

- **`lightkurve`** package and tutorials — `lightkurve.org`
- **NASA Exoplanet Archive** — for TCE labels
- **Shallue & Vanderburg 2018** — "Identifying Exoplanets with Deep Learning"
- **ExoMiner** (NASA Ames) — more recent comparison point
- **Wes McKinney**, *Python for Data Analysis* — free online
- **Andrew Ng**, ML Specialization (Coursera) OR **Aurélien Géron**, *Hands-On Machine Learning* — pick one

---

*Generated in conversation with Claude — keep this file in your repo so the plan survives across sessions.*
