# polisim

A political and economic simulation and prediction system. The goal is to understand macro-level political and economic dynamics using structured historical data, and validate the model by predicting real-world outcomes (Polymarket events, currency crises, regime changes).

---

## Vision

Most economic forecasting ignores political variables. Most political forecasting ignores economic structure. This project combines both, grounded in real data, with a concrete feedback loop: **backtest against history, validate against prediction markets**.

The hypothesis: structural political and economic variables (regime type, inequality, polarization, inflation) can improve prediction of near-term events beyond what markets already price in.

---

## Architecture

### Two-Layer Model

```
┌──────────────────────────────────────────┐
│  MACRO LAYER (slow-moving, structural)    │
│  - Regime type, democracy score           │
│  - Inequality, labor distribution         │
│  - Corruption, civil liberties            │
│  - Historical transition patterns         │
│  Source: V-Dem, World Bank, ILO           │
└──────────────────┬───────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────┐
│  MICRO LAYER (fast-moving, event-level)   │
│  - Election outcomes                      │
│  - Currency crises                        │
│  - Geopolitical events                    │
│  - Policy decisions                       │
│  Source: Polymarket, Metaculus, news      │
└──────────────────────────────────────────┘
```

The macro layer defines the *structural state* of a country. The micro layer generates *testable predictions* against real-world outcomes.

---

## Roadmap

### Phase 1 — Data Pipeline (Weeks 1–2)

**Goal:** Ingest and unify all data sources into a clean country/year panel.

- [ ] Download V-Dem dataset (v-dem.net, requires free registration)
- [ ] Fetch World Bank WDI via `wbdata`: GDP, inflation, unemployment, Gini, exchange rates
- [ ] Fetch IMF WEO data for macro forecasts
- [ ] Pull historical Polymarket resolved markets via API
- [ ] Build unified `data/panel.parquet` — country × year × features
- [ ] Build `data/events.parquet` — country × event × outcome (for micro layer)

**Key files:**
```
data/
  raw/          # raw downloads, not committed
  panel.parquet # unified macro panel
  events.parquet
src/
  ingest/
    vdem.py
    worldbank.py
    imf.py
    polymarket.py
```

---

### Phase 2 — Baseline Model: Replicate Goldstone 2010 (Weeks 3–4)

**Goal:** Reproduce the landmark political instability forecasting paper as a baseline.

**Paper:** Goldstone et al. (2010), "A Global Model for Forecasting Political Instability", *American Journal of Political Science*

**Features used in original model:**
- Regime type (partial democracies are highest risk)
- Infant mortality (proxy for state capacity)
- Presence of ongoing conflict
- Bad neighborhood (neighboring instability)

**Tasks:**
- [ ] Encode the Goldstone feature set from V-Dem + World Bank
- [ ] Train logistic regression on 1955–2000 data, test on 2001–2010
- [ ] Reproduce reported AUC (~0.85)
- [ ] Document where modern data diverges from original

**Output:** `models/goldstone_baseline.pkl` + evaluation notebook

---

### Phase 3 — Extended Macro Model (Weeks 5–7)

**Goal:** Extend Goldstone with richer features and predict economic outcomes in addition to political instability.

**New prediction targets:**
- Currency crisis (30%+ depreciation in 12 months)
- GDP contraction (recession)
- Sovereign debt distress
- Democratic backsliding (V-Dem score decline)

**New features to explore:**
- V-Dem polarization, media freedom, civil society repression
- Inequality (Gini) × regime type interaction
- Debt/GDP ratio, current account deficit
- Historical crisis frequency (Reinhart-Rogoff dataset)

**Tasks:**
- [ ] Feature engineering: lagged variables, rolling means, interaction terms
- [ ] Train gradient boosting model (XGBoost/LightGBM) on panel data
- [ ] Use `shap` to explain predictions — which features drive each forecast
- [ ] Evaluate: AUC for crisis prediction, RMSE for continuous outcomes

---

### Phase 4 — Micro Layer: Polymarket Integration (Weeks 8–10)

**Goal:** Use macro structural features to improve prediction of Polymarket-style events.

**Approach:**
1. For each resolved Polymarket event, identify the relevant country and time window
2. Join with macro panel features (regime score, recent instability, inflation, etc.)
3. Train a model: P(event outcome) = f(macro features + market implied probability)
4. Test whether macro features add signal beyond the market price

**Event categories to target first:**
- National elections (winner prediction)
- Currency/economic crises
- Geopolitical escalation events

**Tasks:**
- [ ] Parse and categorize historical Polymarket events by country/type
- [ ] Build feature join pipeline: event → country → macro panel lookback
- [ ] Train calibrated probability model
- [ ] Evaluate: Brier score vs. Polymarket implied probability baseline

---

### Phase 5 — Simulation & Scenario Engine (Weeks 11–14)

**Goal:** Given current state of a country, simulate forward trajectories.

**Approach:**
- Treat the macro model as a transition function: `state(t+1) = f(state(t), shock)`
- Monte Carlo over plausible shocks (economic downturns, elections, external pressure)
- Output: probability distribution over future states (regime type, economic indicators)

**Use cases:**
- "What happens to Turkey's lira if inflation stays above 40% for 2 more years?"
- "What's the probability of a democratic backslide in Country X given current polarization?"
- "Which countries are most at risk of instability in the next 24 months?"

**Tasks:**
- [ ] Define state vector and transition model
- [ ] Implement Monte Carlo simulation engine
- [ ] Build simple CLI/notebook interface for scenario queries
- [ ] Visualize trajectories (heatmaps, time series fan charts)

---

### Phase 7 — Policy Impact Modeling (Weeks 15–18)

**Goal:** Model the effect of specific government policy actions on economic and political outcomes.

**The question:** Given country X in structural state S, if policy P is enacted, what's the expected outcome on dimension D (GDP, stability, inequality, currency)?

**What research already tells us:**

| Policy | Key finding | Source |
|--------|-------------|--------|
| Austerity | Spending cuts more contractionary than tax hikes; multiplier varies with economic slack | Blanchard & Leigh (IMF 2013) |
| Central bank independence | Reduces inflation, effect weaker in low-income countries | Cukierman; Alesina & Summers |
| Capital controls | Reduce currency volatility short-term, limited long-run effect | Ostry et al. (IMF) |
| Trade liberalization | Mixed growth effects; distributional impact large and often ignored | Rodrik; Autor et al. |
| Minimum wage | Small employment effects in rich countries, larger in developing | Card & Krueger; Dube |
| IMF structural adjustment | Reduces deficits but raises inequality and instability risk | Vreeland (2003) |
| Electoral systems | PR → more redistribution, more coalition fragility vs. majoritarian | Persson & Tabellini |

**Key theoretical framework:** Dani Rodrik's *One Economics, Many Recipes* — the same policy produces different outcomes depending on institutions, state capacity, and regime type. This is the theoretical backbone of Phase 7: structural state as moderator.

**Underexplored angle this project can address:** Most research treats policies in isolation. Very little models **sequencing and combinations** (e.g. austerity + capital controls + election year simultaneously). That interaction space is largely unmapped.

**Data sources:**

| Source | What |
|--------|------|
| [CPDS](https://cpds-data.org) | Government partisanship, welfare spending, labor policy (OECD) |
| [Global Trade Alert](https://globaltradealert.org) | Real-time protectionist/liberalizing trade actions |
| [IMF Conditionality DB](https://imf.org) | Policies required for IMF loans + post-program outcomes |
| [OECD Tax/Trade DBs](https://oecd.org) | Tariff changes, tax policy over time |
| [World Bank SWIID](https://fsolt.org/swiid) | Inequality pre/post policy changes |
| [GDELT](https://gdeltproject.org) | Government actions from news in near real-time (protests suppressed, sanctions, military deployments) |
| [REIGN](https://oefdatascience.github.io/REIGN.github.io) | Leader characteristics, election timing, irregular exits (coups, resignations) |
| [NELDA](https://nelda.co) | Election irregularities: fraud, violence, opposition bans |
| [Global Sanctions DB](https://globalsanctionsdatabase.com) | Sanctions imposed/lifted by country/year |
| [UCDP](https://ucdp.uu.se) | Armed conflict, government vs. rebel, civilian targeting |
| [CIRI](http://www.humanrightsdata.com) | Government human rights practices (torture, political imprisonment) |
| [ILOSTAT](https://ilostat.ilo.org) | Labor law changes, unionization rates, minimum wage by country/year |

**Approach:**
- Encode policy events as discrete interventions: (country, year, policy type, magnitude)
- Use **difference-in-differences** and **synthetic control** methods to estimate causal effects
- IMF program conditions as natural experiments (exogenous policy shocks)
- Regime type and structural state as moderators — same policy, different outcomes in different contexts

**Tasks:**
- [ ] Build policy event dataset from CPDS + Global Trade Alert + IMF conditionality + GDELT
- [ ] Implement synthetic control estimator for policy evaluation
- [ ] Train heterogeneous treatment effect model: outcome = f(policy, structural_state)
- [ ] Model policy combinations and sequencing, not just isolated interventions
- [ ] Answer concrete questions:
  - Does austerity (spending cuts vs tax hikes) differ in instability impact?
  - Do trade tariffs stabilize or destabilize EM currencies?
  - Does central bank independence reduce inflation across regime types?
- [ ] Integrate with simulation engine (Phase 5): allow users to inject policy interventions into forward scenarios

---

### Phase 6 — Validation & Iteration (Ongoing)

- [ ] Live Polymarket tracking: submit predictions before markets resolve, score retrospectively
- [ ] Compare to superforecaster aggregates (Metaculus, Good Judgment Open)
- [ ] Publish methodology notes and results

---

## Data Sources

| Source | What | Access |
|--------|------|--------|
| [V-Dem](https://v-dem.net) | Political regime, democracy, polarization, ~500 vars | Free download after registration |
| [World Bank WDI](https://data.worldbank.org) | GDP, inflation, unemployment, Gini | Free API (`wbdata`) |
| [IMF WEO](https://imf.org/weo) | Macro forecasts + actuals | Free download |
| [Reinhart-Rogoff](https://www.carmenreinhart.com/data) | Historical crises (currency, debt, banking) | Free download |
| [Polymarket](https://polymarket.com) | Prediction market outcomes | API |
| [Metaculus](https://metaculus.com) | Forecaster aggregates | API |
| [ILO](https://ilostat.ilo.org) | Labor statistics, employment by sector | Free API |
| [BIS](https://bis.org/statistics) | Exchange rates, credit, banking | Free download |
| [CPDS](https://cpds-data.org) | Government partisanship, welfare, labor policy | Free download |
| [Global Trade Alert](https://globaltradealert.org) | Trade policy actions in near real-time | Free download |
| [IMF Conditionality DB](https://imf.org) | Policy conditions for IMF loans + outcomes | Free download |
| [GDELT](https://gdeltproject.org) | Government actions from news (protests, sanctions, military) | Free download |
| [REIGN](https://oefdatascience.github.io/REIGN.github.io) | Leader characteristics, coups, irregular exits | Free download |
| [NELDA](https://nelda.co) | Election irregularities by country/year | Free download |
| [Global Sanctions DB](https://globalsanctionsdatabase.com) | Sanctions imposed/lifted | Free download |
| [UCDP](https://ucdp.uu.se) | Armed conflict episodes | Free download |
| [CIRI](http://www.humanrightsdata.com) | Government human rights practices | Free download |

---

## Prior Art

- **Goldstone et al. (2010)** — foundational instability forecasting model
- **ViEWS** (Uppsala) — subnational conflict early warning, open source
- **PITF** — US government political instability task force, published methodology
- **IMF Early Warning System** — currency/banking crisis prediction framework
- **Blanchard & Leigh (IMF 2013)** — fiscal multipliers and austerity effects
- **Vreeland (2003)** — IMF structural adjustment and inequality/instability
- **Persson & Tabellini** — electoral systems and redistribution
- **Rodrik, *One Economics Many Recipes*** — institutions as moderators of policy outcomes

---

## Stack

- Python 3.11+
- `pandas`, `polars` — data wrangling
- `wbdata`, `imf-reader` — data ingestion
- `xgboost`, `lightgbm` — modeling
- `shap` — explainability
- `matplotlib`, `seaborn`, `plotly` — visualization
- `jupyter` — exploration notebooks

---

## Getting Started

```bash
git clone https://github.com/jvalansi/polisim
cd polisim
pip install -r requirements.txt

# Phase 1: ingest data
python src/ingest/worldbank.py
python src/ingest/vdem.py  # requires manual V-Dem download first

# Run baseline model
jupyter notebook notebooks/01_goldstone_baseline.ipynb
```

---

## Contributing

This is an exploratory research project. If you're interested in political economy modeling, forecasting, or data science, feel free to open an issue or PR.
