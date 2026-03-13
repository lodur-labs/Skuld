# Correlation-Network Research System for Testing Lead-Lag Information
*Draft architecture and implementation plan*

## 1. Core thesis

The **first major step** is to test whether a **plain correlation network** contains **lead-lag information** that is economically meaningful and not just contemporaneous co-movement.

In practical terms, the first research question is:

> If stock A experiences a large move today, and stock B is strongly connected to A in a correlation network built only from past data, does B tend to move later in the same direction often enough to be useful?

This is the correct first gate because:

- the broader research thesis is about **slow incorporation of information** and **network spillovers**
- momentum is motivated by **slow reaction to new information**, asymmetric reactions, and bandwagon effects
- factor performance is cyclical, so any claimed edge must survive different market environments
- Pedersen's network model specifically predicts **spillovers, momentum, fundamental momentum, and reversal**, which implies that relationships between assets can matter beyond isolated single-stock momentum

If a plain correlation network does **not** show lead-lag structure, then adding LLMs, richer graphs, or text features is premature.

---

## 2. Research goal of the system

The system should support three escalating goals:

### Goal A — Scientific validation
Determine whether a correlation-derived asset network contains statistically meaningful and stable lead-lag information.

### Goal B — Strategy research
Determine whether that information can be converted into a tradable signal after basic controls for market/sector effects and transaction costs.

### Goal C — Extension platform
Provide an architecture that can later support:
- other markets
- event-conditioned networks
- earnings/news-based leader shocks
- text/LLM enrichment
- alternative graph constructions such as partial-correlation, supply-chain, co-mention, or factor-residual networks

---

## 3. High-level research logic

The system should enforce this logic:

```text
Prices/returns
  -> build historical correlation network
  -> detect leader shocks
  -> measure follower/neighbor delayed response
  -> compare against controls
  -> turn propagation into a network score
  -> backtest
  -> evaluate by regime / market / cost assumptions
```

This is deliberately simple. The idea is to **earn the right to complexity**.

---

## 4. Why this first step is justified

### 4.1 Pedersen motivation
Pedersen's model implies that investors learn through networks, disagreement can persist, and prices can exhibit:
- network spillovers
- momentum
- fundamental momentum
- reversals
- bursts of volume and volatility

That makes a network-based propagation hypothesis a natural empirical object.

### 4.2 Momentum motivation
Momentum is described as persistence in relative performance, often linked to:
- slow reaction to new information
- disposition effect
- bandwagon behavior

That makes it reasonable to test whether persistence appears **between connected assets**, not only within the same asset.

### 4.3 Factor-investing motivation
Factor returns are cyclical, and multiple factors can be combined because they are often not highly correlated. So any network effect that survives testing could later become:
- a standalone signal
- a conditioning variable
- a complementary factor overlay

---

## 5. What “success” means at Phase 1

The correlation network “works” only if the following are true:

1. **Leader shocks predict neighbor returns with a lag**
   - not just same-day co-movement

2. **Real neighbors outperform controls**
   - random stocks
   - same-sector controls
   - market-matched controls

3. **Effect survives across subperiods**
   - not only one bubble or one sector cycle

4. **Effect survives basic neutralization**
   - not fully explained by market beta or sector beta

5. **Effect is at least directionally tradable**
   - even a small edge can be interesting if consistent and liquid

If these fail, the honest conclusion is:
> a plain correlation network does not contain enough lead-lag information to justify the next layer.

---

## 6. Recommended architecture

Build the research platform as **four clean layers**:

```text
DATA
  -> FEATURE ENGINEERING
      -> SIGNAL GENERATION
          -> BACKTEST / EVALUATION
```

Each layer must be independently testable.

### 6.1 Data layer
Responsibilities:
- ingest raw market data
- normalize ticker identities
- manage universes per market
- store adjusted prices, volumes, metadata, events

Outputs:
- canonical tables / Parquet datasets

### 6.2 Feature layer
Responsibilities:
- returns
- rolling vol
- rolling correlations
- sector residual returns
- shock flags
- future evaluation windows
- market regime labels

Outputs:
- point-in-time-safe features

### 6.3 Signal layer
Responsibilities:
- network construction
- leader shock detection
- follower score construction
- control-score generation
- candidate alpha signals

Outputs:
- daily or weekly cross-sectional signal scores

### 6.4 Backtest / evaluation layer
Responsibilities:
- ranking
- portfolio formation
- turnover
- slippage
- costs
- performance attribution
- regime analysis
- market comparison

Outputs:
- reproducible result bundles

---

## 7. Technology recommendations

## 7.1 Recommended stack

### Core language
- **Python 3.11+**

Reason:
- dominant in quant research
- strongest ecosystem for fast experimentation
- easiest for graph, ML, NLP, and backtesting integration

### Dataframes
- **Polars**
- optionally Pandas only for compatibility layers

Reason:
- faster and more memory-efficient than Pandas for many research workloads
- good for large multi-market pipelines

### Storage
- **Parquet** for datasets
- **DuckDB** for querying and joins
- optional **Postgres** for metadata / event registry if the project becomes more application-like

Recommendation:
- start with **Parquet + DuckDB**
- do **not** start with a heavyweight database unless you actually need one

### Graph tools
- **NetworkX** for first implementation
- **igraph** if graph scale or repeated graph computations become a bottleneck

Recommendation:
- start with **NetworkX**
- switch only if profiling says so

### Numerical / stats
- NumPy
- SciPy
- statsmodels
- scikit-learn

### Backtesting
- **vectorbt** for research speed
- optionally a custom lightweight engine for exact portfolio logic

Recommendation:
- start with **custom event-study code + vectorbt for strategy testing**
- avoid overcommitting to bloated backtesting frameworks early

### Visualization
- matplotlib
- plotly optional for interactive exploration

### Configuration / orchestration
- pydantic-settings or simple YAML configs
- Typer for CLI
- pytest for tests

### Experiment tracking
- lightweight first:
  - filesystem artifacts
  - JSON metadata
  - notebooks only for presentation, not source of truth
- optional later:
  - MLflow or Weights & Biases

---

## 8. Recommended project structure

```text
correlation-network-research/
│
├── data/
│   ├── raw/
│   ├── intermediate/
│   ├── processed/
│   └── external/
│
├── configs/
│   ├── markets/
│   │   ├── oslo.yaml
│   │   ├── sweden.yaml
│   │   └── us_small_caps.yaml
│   ├── strategy/
│   └── costs/
│
├── src/
│   ├── data/
│   │   ├── loaders.py
│   │   ├── schemas.py
│   │   ├── universe.py
│   │   └── corporate_actions.py
│   │
│   ├── features/
│   │   ├── returns.py
│   │   ├── volatility.py
│   │   ├── correlations.py
│   │   ├── residuals.py
│   │   ├── shocks.py
│   │   └── regimes.py
│   │
│   ├── network/
│   │   ├── builders.py
│   │   ├── filters.py
│   │   ├── diagnostics.py
│   │   └── propagation.py
│   │
│   ├── signals/
│   │   ├── network_score.py
│   │   ├── controls.py
│   │   └── baseline_momentum.py
│   │
│   ├── backtest/
│   │   ├── engine.py
│   │   ├── portfolio.py
│   │   ├── costs.py
│   │   └── metrics.py
│   │
│   ├── evaluation/
│   │   ├── event_study.py
│   │   ├── regime_analysis.py
│   │   ├── cross_market.py
│   │   └── reports.py
│   │
│   └── utils/
│       ├── dates.py
│       ├── logging.py
│       └── io.py
│
├── experiments/
│   ├── 001_oslo_obx_correlation_network.py
│   ├── 002_random_control_tests.py
│   ├── 003_sector_neutralized_network.py
│   └── 004_cross_market_replication.py
│
├── notebooks/
│   ├── exploratory_only/
│   └── presentation/
│
├── tests/
│   ├── test_features.py
│   ├── test_network.py
│   ├── test_no_lookahead.py
│   └── test_backtest.py
│
└── README.md
```

---

## 9. Data requirements

## 9.1 Minimum viable data for Phase 1
You do **not** need fundamentals or LLM data yet.

You need:

- daily adjusted close prices
- daily volume
- ticker / identifier history
- sector classification
- delisting information if possible
- benchmark index prices
- market calendar info

Optional but useful:
- market cap
- bid-ask spread proxy
- corporate actions metadata

---

## 10. Where to get data

Use different sources depending on seriousness and budget.

## 10.1 Cheap / accessible research start
### Stooq / Yahoo Finance / Alpha Vantage / Twelve Data / EODHD
Use only for:
- prototyping
- early pipeline testing
- code validation

Do **not** trust these blindly for final conclusions, especially for:
- delistings
- total return quality
- adjusted prices
- coverage consistency across small markets

### yfinance
Useful for:
- initial prototyping
- index-level regime studies
- quick sanity checks

Bad for:
- institutional-grade reproducibility
- historical constituent accuracy
- some international coverage issues

Recommendation:
- acceptable for the first local prototype
- not acceptable as final thesis-grade source if the result matters

## 10.2 Better research-quality sources
### EOD Historical Data / Borsdata / Financial Modeling Prep / Polygon / Refinitiv / Bloomberg / FactSet
Preferred depending on access.

For Oslo/Nordics specifically:
- **Euronext / Oslo Børs official sources** for index and disclosure context
- **Borsdata** can be useful for Nordic equities/fundamentals if coverage fits your needs
- institutional feeds like **Refinitiv, FactSet, Bloomberg** are better if you have university access

### Official exchange / issuer data
For event-based later phases:
- Oslo Børs / Euronext news feed and issuer disclosures
- company investor-relations pages
- regulatory filings

## 10.3 Recommended data strategy
### Phase 1
- use **EODHD or similar mid-tier paid source** if you want sane engineering fast
- use **Yahoo/yfinance only for pipeline prototyping**

### Phase 2+
- move to:
  - official exchange metadata
  - a better professional historical dataset
  - event/disclosure feeds

---

## 11. Market coverage design

The architecture should assume multiple markets from the start.

Each market should be configurable by:
- exchange
- timezone
- currency
- universe definition
- benchmark index
- sector taxonomy
- cost assumptions
- calendar

Example market config:

```yaml
market_id: oslo_obx
exchange: XOSL
timezone: Europe/Oslo
currency: NOK
benchmark: OBX
universe_rule: obx_constituents_or_liquid_proxy
returns_frequency: daily
correlation_window_days: 126
max_neighbors: 5
shock_zscore_threshold: 2.0
```

This lets you later run:

- Oslo OBX
- Oslo broader universe
- Sweden
- Denmark
- Nordic small caps
- US small caps

without rewriting the system like a maniac.

---

## 12. Universe design

Start with the cleanest universe first.

### Phase 1 recommendation
- **OBX or liquid Oslo subset**

Why:
- better liquidity
- less microcap noise
- less fake lead-lag due to stale prices
- more realistic implementation

### Phase 2
- broader Oslo universe
- Euronext Growth / smaller caps
- other Nordic markets

This order matters because small-cap “alpha” is often just execution fantasy wearing a fake moustache.

---

## 13. First-phase network design

The initial network should be deliberately simple.

## 13.1 Rolling correlation network
For each rebalance date:
1. take trailing returns window, e.g. 126 or 252 trading days
2. compute pairwise return correlations
3. remove self-links
4. keep only strong edges or top-k neighbors

Example rules:
- keep edges with correlation > 0.4 or 0.5
- or keep top 3–5 neighbors per stock

## 13.2 Time-varying graph
The graph should be re-estimated on a schedule:
- monthly is a good default
- weekly is usually overkill early
- quarterly may be too sluggish

## 13.3 Diagnostics
The system should record:
- average degree
- degree distribution
- within-sector share of edges
- graph stability across periods
- component sizes

If the graph is unstable garbage, say so and move on.

---

## 14. Leader shock design

Define a plain price-based leader shock before anything fancy.

### Positive shock example
A stock is a leader on day t if:
- daily return > 2 rolling std devs
or
- daily return > 3% and abnormal versus sector

### Negative shock example
Same in reverse.

### Recommendation
Use both:
- absolute shock definition
- abnormal shock relative to market/sector

Because if all oil names jump on the same oil price move, that is not evidence of stock-to-stock diffusion.

---

## 15. Phase-1 evaluation methodology

## 15.1 Event study
For each leader shock:
- identify neighbors from the **pre-shock** network
- compute average neighbor return over:
  - t+1
  - t+1 to t+3
  - t+1 to t+5
  - t+1 to t+10

Do this separately for:
- positive shocks
- negative shocks

## 15.2 Controls
Compare against:
- random stocks
- same-sector random stocks
- same-size random stocks if available
- sector basket residuals

## 15.3 Lead-lag test
Estimate:
- cross-correlation with lags
- predictive regressions
- network-weighted neighbor return models

Example:
```text
future_return_j,t+1 = alpha + beta * network_weighted_shock_t + controls + error
```

## 15.4 Minimal success criteria
Only continue if most of the following hold:
- sign is consistent
- lagged neighbor effect exists beyond same-day
- stronger than random controls
- persists across subperiods
- not entirely explained by market/sector exposure

---

## 16. Backtesting design

Only after the event-study evidence looks non-embarrassing.

### 16.1 Network score
For stock j at day t:
```text
NetworkScore_j,t = sum_i (w_ij * Shock_i,t)
```

Variants:
- weighted by correlation
- weighted by standardized leader return
- weighted by leader abnormal return

### 16.2 Portfolio rules
Start simple:
- long top decile / quintile
- optional short bottom decile / quintile
- rebalance daily or weekly
- hold 1–5 days initially

### 16.3 Cost model
At minimum include:
- fixed bps commissions
- spread/slippage assumption
- turnover tracking

Do not report pre-cost results as if they mean anything. That’s how people accidentally lie with math.

---

## 17. Regime analysis

Yes, market phase matters. It matters a lot.

Momentum and propagation effects can be regime-dependent. The system should test at least:

- bull regimes
- bear regimes
- sideways / low-trend regimes
- high-volatility vs low-volatility regimes

### Simple regime labels
Examples:
- benchmark index above/below 200-day moving average
- realized market volatility terciles
- drawdown state
- trend strength

### Why this matters
A network strategy may work mainly in:
- panic spillovers
- sector booms
- crisis contagion
- meme/frenzy periods

If you do not test regimes, you may average away the only place the signal actually exists.

---

## 18. Controls against false positives

This system must protect against the most common nonsense.

### 18.1 No lookahead
- network at time t must use only past data
- universe membership must be point-in-time when possible
- no future-adjusted labels leaking backward

### 18.2 Sector contamination
- test sector-neutral residual returns
- compare to same-sector controls

### 18.3 Stale prices / illiquidity
- use liquid universe first
- later include volume filters, price filters, ADV filters

### 18.4 Survivorship bias
- include delisted names where possible
- at minimum document this limitation explicitly

### 18.5 Multiple testing
- predefine core windows and thresholds
- keep exploratory work separate from confirmatory tests

---

## 19. Phased roadmap

## Phase 0 — Infrastructure
Build:
- data ingestion
- canonical schema
- feature pipeline
- reproducible experiment runner

Deliverable:
- one clean market dataset and one reproducible baseline experiment

## Phase 1 — Plain correlation network
Build:
- rolling correlation network
- leader shock detection
- neighbor event studies
- control comparisons

Go / no-go condition:
- evidence of lagged neighbor response beyond controls

## Phase 2 — Tradable signal
Build:
- network score
- simple portfolio
- cost-aware backtest
- regime analysis

Go / no-go condition:
- effect remains economically meaningful after costs

## Phase 3 — Better network construction
Possible upgrades:
- partial-correlation network
- sector-residual network
- lag network
- event-conditioned graph

## Phase 4 — Event and text enrichment
Add:
- earnings events
- disclosure timestamps
- text tone / FinBERT / LLM structured extraction

## Phase 5 — Cross-market replication
Run on:
- Sweden
- Denmark
- Nordic smaller names
- US small caps

---

## 20. Best architectural recommendation

If you want the strongest balance of:
- realistic quant tooling
- implementation speed
- maintainability
- future NLP/network expansion

then the best recommendation is:

### Recommended stack
- **Python**
- **Polars**
- **DuckDB**
- **Parquet**
- **NetworkX**
- **statsmodels / scikit-learn**
- **vectorbt**
- **pytest**
- **YAML configs**

### Why this is the best fit
- close to what modern quant researchers actually use
- easy to extend to multiple markets
- strong enough for event studies, cross-sectional ranking, and graph analysis
- easy to add NLP/LLM later
- easy for a coding assistant to help with in practical Python terms

---

## 21. What should be true before moving to the next step

Before going from **plain correlation network** to anything more advanced, the following should be true:

### Must be true
- there is a measurable lagged follower response
- effect is stronger than controls
- effect is stable across at least multiple subperiods
- effect is not purely same-day sector co-movement
- effect remains after simple cost assumptions in liquid names

### Nice to have
- some recurring leader/follower names
- stronger effect in certain regimes
- edge survives mild parameter variation

If these are false, the correct move is:
- reject the plain correlation-network hypothesis
- or switch to a better graph type
- or switch markets
- not to throw LLM glitter on statistical roadkill

---

## 22. Future extensions once Phase 1 is proven

If the first gate passes, the architecture should support:

### Better graphs
- partial correlation
- Granger-causal edges
- factor-residual similarity
- supply-chain edges
- news co-mention graph

### Better leader events
- earnings surprise
- guidance update
- disclosure shock
- volume/attention spike

### NLP / LLM
- issuer disclosure tone
- structured extraction from filings
- multilingual text processing for Nordic markets
- event classification

### Portfolio integration
- blend network signal with:
  - momentum
  - value
  - quality
  - earnings drift

---

## 23. Final recommendation

Yes: the **first large step** should be to **prove or disprove that a plain correlation network contains lead-lag information**.

That is the right first gate because it is:
- logically aligned with the Pedersen-style network hypothesis
- simple enough to test honestly
- strong enough to falsify
- extensible to other markets
- a clean prerequisite before introducing richer network logic or LLM-based features

The system should therefore be built first as a **multi-market, point-in-time-safe, reproducible research platform** centered on:

1. historical price ingestion  
2. rolling correlation graph construction  
3. leader-shock event studies  
4. control comparisons  
5. cost-aware backtesting  
6. regime and cross-market evaluation

Only after that should the project move to:
- alternative graph definitions
- event-conditioned networks
- disclosure data
- LLM features

That sequence is not just tidy. It is the difference between actual research and self-inflicted quant fan fiction.

---

## 24. References used as conceptual basis

- Pedersen, *Game on: Social networks and markets*
- Berger, Israel, Moskowitz, *The Case for Momentum Investing*
- Fidelity, *An Overview of Factor Investing*
- Prior synthesis report: *De redes sociais a LLMs: desenhando um modelo replicável para a bolsa de Oslo*
