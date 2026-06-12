# time2buy

CLI screener for HOSE stocks with two strategies — **compounders for
buy-and-hold (default)** and **value re-rating trades (`--value`)** — with a
**per-sector cap (default 3)** so a single hot sector (typically banks) cannot
dominate the list. Sectors are real ICB level-2 industries (Banks, Technology,
Food & Beverage, Utilities, Chemicals… ~19 total); output is capped at 30
picks, tier-prioritized VN30 → bluechip → midcap → penny.

```bash
pip install -r requirements.txt
python3 -m time2buy                  # portfolio advice + compounder screen
python3 -m time2buy --capital 500000000  # size positions for 500M VND
python3 -m time2buy --value          # >= 20% below intrinsic value
python3 -m time2buy --value --mos 0.35  # stricter margin of safety
python3 -m time2buy --per-sector 5   # allow 5 picks per sector
python3 -m time2buy --top 10         # shorter list (0 = no overall cap)
python3 -m time2buy --json           # machine-readable output
python3 -m time2buy --refresh        # bypass the 12h local cache
python3 -m time2buy --flow           # money-flow screener (VN100, see below)
python3 -m time2buy --flow --universe HOSE  # expand to all ~400 HOSE stocks
```

## Portfolio advice (skin in the game)

The default output is **actionable advice**, not a watchlist: up to 12
positions sized by conviction (score-weighted, ≤15% per stock, ≤25% per
sector, shortfall stays cash), with VND amounts and share counts rounded to
HOSE board lots for your `--capital`. Every position gets a call:

- **BUY** — trailing P/E ≥10% below the growth-anchored fair P/E
  (`fair P/E = 10 + 60 × profit CAGR`, capped 10–22×);
- **ACCUMULATE** — at or below fair P/E;
- **WAIT** — quality at the wrong price: a limit price is printed; place the
  order and be patient.

Exits are decided **in advance** (the only honest way to hold): sell on
worst-year ROE < 10% / bank NPL > 2.5%, sell on a structural (non-cyclical)
profit break, trim above 25× P/E, otherwise review at each audited annual.

This is the tool's investment advice, generated from public data for its
owner — who owns every outcome of following it.

## Money-flow screener (`--flow`)

Detects stocks where capital is entering aggressively relative to their recent
baseline — a transition from quiet accumulation to momentum. Runs across the
VN100 universe by default (`--universe HOSE` for all ~400 stocks).

**Four signals, combined into a composite score:**

| Signal | Measure | Weight |
|---|---|---|
| **CMF 20** | Chaikin Money Flow (20-day) — price position within range × volume | 40% |
| **Order-flow Z** | Z-score: 5d avg net buy volume vs 20d baseline | 30% |
| **Foreign-flow Z** | Z-score: 5d avg foreign net value (VND) vs 20d baseline | 20% |
| **Volume surge** | 5d avg volume / 20d avg volume − 1 | 10% |

**Qualification filters:** CMF > 0.03 (positive inflow), order-flow Z > 0.5σ,
5d avg net order volume must be positive (absolute buying, not just "less
selling"), and minimum 1bn VND average daily trade value (liquidity gate).

**Stop-loss:** current price − 2 × ATR14 (14-day Average True Range). The risk
section warns when the stop is < 3% from current price (likely triggered by
daily noise — consider widening to 3× ATR or using recent swing lows).

```
 # BAF   Midcap  Food & Bev   35,050  Score:0.70  CMF:+0.54  OrdFlZ:+1.6σ  FgnFlZ:+1.0σ  Vol:+14%  P5d:+0.3%
   Evidence: CMF +0.54 (20d); net order flow +1.6σ (5d avg +643K net shares/day); foreign net +25.7bn VND (5d, +1.0σ); volume 1.1× 20d avg
   Risk:     CMF >0.4 — inflow may be near exhaustion; stop-loss only -1.8% away
   Stop-loss: 34,429 VND (-1.8% from current)  [2× ATR14 = 311 VND]
```

## Two modes, two strategies

**Hold mode (default)** finds *compounders* — the FPT/CTR-class businesses
that almost never trade 20% cheap and are structurally excluded by a discount
screen. It is the default because it fits the Vietnamese market best: with
~85–90% retail participation and momentum-driven pricing, cheap stocks can
stay cheap for years, while a durable high-ROE business pays you through its
own compounding regardless of whether the crowd re-rates it. No discount
required; instead it demands durability and ranks by a compounding-quality
score (40% growth, 30% profitability, 30% consistency):

- total-profit CAGR ≥ 5% (uses **EBIT** for non-financials and **ROA × total
  assets** for banks — real statement data; per-share EPS would punish
  Vietnamese stock dividends, which are economically splits);
- ROE ≥ 13% average **and ≥ 10% in the worst single year** (durability, not
  averages);
- ≤ 2 down-profit years, max year-over-year profit swing 80% (kills the
  commodity cyclicals that look cheapest at the top of their cycle);
- trailing P/E ≤ 25 — quality, but never at bubble prices; banks NPL ≤ 2.5%.

**Value mode (`--value`)** finds *re-rating trades*: quality-filtered stocks
≥20% below a conservative intrinsic value (`--mos` to adjust). Buy below IV,
sell at updated IV, monitor quarterly. Trailing-multiple screens inevitably
surface cyclicals near peak earnings — fine for this active strategy, wrong
for buy-and-forget. Best used opportunistically, e.g. in market-wide
corrections when even compounders go on sale.

## Architecture

The valuation logic is fully decoupled from the data source:

```
time2buy/
  models.py          # provider-agnostic dataclasses (Quote, FundamentalRecord,
                     # Valuation, Sector, Tier, parameter objects)
  valuation.py       # pure intrinsic-value math — no I/O, no provider imports
  screener.py        # orchestration against the MarketDataProvider interface
  providers/
    base.py          # MarketDataProvider ABC (group_symbols/quotes/fundamentals)
    vci.py           # Vietcap implementation: endpoints, ICB codes, caching
  cli.py             # argparse + rendering
tests/
  test_valuation.py  # valuation tests on synthetic data, zero network
```

To add another data source (TCBS, SSI, a CSV snapshot…), implement the three
`MarketDataProvider` methods and pass the instance to `screener.screen()` —
nothing in `models`/`valuation`/`screener` changes. Run tests with
`python3 -m unittest discover -s tests`.

## Why these valuation methods for Vietnam

A single DCF-style model does not fit the Vietnamese market, so the tool picks
the method institutional research (SSI, VNDirect, Vietcap, HSC) actually uses
per sector:

| Sector | Method | Why |
|---|---|---|
| Banks, brokers, insurers (≈35–40% of VN30 cap) | **Justified P/B** (single-stage residual income): `fair P/B = (ROE − g) / (COE − g)` on current BVPS | SBV assigns credit-growth quotas, so "free cash flow" is meaningless for VN banks; book value and ROE are the best-measured inputs. This is the standard bank methodology in Vietnamese broker research. |
| Real estate developers | **Historical-median P/B band** (clamped 0.8–1.5×) on BVPS | VAS recognizes revenue on handover, making P/E extremely lumpy; full RNAV is not automatable. Book-based bands are the stable proxy. |
| Other non-financials | 50/50 blend of **5y-median P/E reversion** and a **conservative Graham growth formula** (yield-adjusted to VND, multiplier capped at 15×) | Mirrors broker practice of blending DCF with target multiples; mean-reversion of P/E bands is a documented profitable signal on HOSE (Fama-French value premium is significant in Vietnam). |

### Earnings-quality guards (the VAS trap)

Vietnamese accounting (VAS) lets one-off gains (asset sales, revaluations) blow
up TTM EPS — screens on raw low P/E pick up fake bargains. The tool therefore:

- caps TTM EPS at the **median** of the last 4 annual EPS grown one year
  (e.g. VCG 2025 EPS spiked 1,527 → 6,366 VND on a divestment; the median
  anchor ignores it);
- uses **3-year average ROE**, requires ≥ 8% (banks ≥ 10%);
- rejects banks with **NPL > 3.5%** (book value not trustworthy);
- requires ≥ 3 years of financial history and positive EPS/BVPS.

### Parameters (Vietnam, 2025–2026)

- Cost of equity: 14% banks, 14.5% other financials (broker range 13–15%,
  built from a normalized 4.5% risk-free rate + ~8.5% Vietnam ERP per
  Damodaran).
- Terminal growth `g` = 4% (broker convention 3–5%, deliberately below
  nominal GDP).
- Fair P/E clamped to 6–16× (VN-Index 10y P/E range ≈ 10–19×, mean ≈ 14–15×).
- EPS growth capped at 15%/yr in all models.

### Tiers

| Tier | Definition |
|---|---|
| VN30 | current VN30 index member |
| Bluechip | market cap ≥ 25,000 bn VND (≈ $1B), not in VN30 |
| Midcap | market cap 3,000–25,000 bn VND |
| Penny | price < 10,000 VND and market cap < 3,000 bn |

## Data

Vietcap (VCI) public endpoints, no API key required:
- `trading.vietcap.com.vn/api/price/symbols/getByGroup` — index constituents,
- `…/price/symbols/getList` — live price board (batch),
- `iq.vietcap.com.vn/api/iq-insight-service/v1/company/{sym}/statistics-financial`
  — TTM + annual ratios (P/E, P/B, ROE, NPL…),
- `…/v2/company/search-bar` — ICB sector classification.

Responses are cached in `~/.cache/time2buy/` for 12 hours (`--refresh` to
bypass). The official `vnstock` wrapper is deliberately not used at runtime:
its v4 ratio dataframe mislabels period columns.

## Disclaimer

A screener, not investment advice. Intrinsic values are model outputs from
public, partially unaudited data; cyclicals at peak earnings can still look
cheap. Always do fundamental homework before buying.
