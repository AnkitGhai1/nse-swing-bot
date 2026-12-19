# Backtest report — 19 Dec 2026

**Decision:** Self-tuned rules adopted: beat defaults on unseen data (edge 0.019%/day vs 0.015%/day; typical capital ₹46,387 vs ₹45,754).

**Edge check:** passed (profitable on unseen data after costs).

History: ~6 years, 8 walk-forward folds (train on 2 years → test on the next 6 months the tuner never saw, then slide forward). Everything below is from the unseen test periods only.

## Trades you would actually have taken (unseen data, after 0.30% costs)

| Rules | Trades | Win rate | Avg/trade | Avg win / loss | Avg hold | Edge per day | Profit factor |
|---|---|---|---|---|---|---|---|
| Self-tuned | 166 | 42.2% | 0.222% | 6.54% / -4.39% | 11.4d | 0.0194% | 1.09 |
| Default | 153 | 42.5% | 0.155% | 5.59% / -3.86% | 10.7d | 0.0145% | 1.07 |

## Your capital, simulated (3 slots, live sizing rules, compounding, 3.8 years)

Median of 60 simulations with shuffled tie-breaks, plus the worst 10%.

| Rules | Typical result | Bad-luck result | CAGR | Max drawdown | Bad-luck drawdown | Trades taken |
|---|---|---|---|---|---|---|
| Self-tuned | ₹40,000 → ₹46,387 | ₹37,714 | 4.0% | 25.8% | 31.4% | 160 |
| Default | ₹40,000 → ₹45,754 | ₹39,381 | 3.8% | 14.7% | 19.3% | 160 |

## Do the upgrades help? (whole history, trades actually taken)

One switch changed at a time, everything else at defaults. Not walk-forward,
so read it as a sanity check, not proof.

| Variant | Trades | Win rate | Avg/trade | Edge per day | Profit factor |
|---|---|---|---|---|---|
| Default rules (all upgrades on) | 241 | 39.4% | -0.054% | -0.0054% | 0.98 |
| without market-regime filter | 438 | 42.7% | 0.516% | 0.0541% | 1.22 |
| without relative-strength filter | 253 | 34.0% | -0.589% | -0.0632% | 0.78 |
| without trailing stop | 241 | 39.4% | -0.054% | -0.0054% | 0.98 |
| without sector cap (3 per sector allowed) | 245 | 38.0% | -0.232% | -0.0233% | 0.91 |

## Adoption checks

- ✅ enough trades
- ✅ profitable after costs
- ✅ profit factor > 1
- ✅ edge/day beats defaults by 10%+
- ✅ capital simulation agrees

## Overfitting check

- Edge per day in training windows: 0.0769%
- Edge per day in the unseen windows right after: -0.0118%
- Retention: -15% (70%+ is healthy; under ~40% means the tuner is mostly fitting noise)
- Parameter changes between folds: 4 of 7 (frequent flipping = unstable, less trustworthy)

## Live parameters now in use

```json
{
  "min_score": 70,
  "rsi_low": 45,
  "rsi_high": 65,
  "vol_mult": 1.2,
  "near_high_pct": 0.97,
  "stop_atr": 2.0,
  "target_atr": 4.0,
  "trail_atr": 0.0,
  "max_hold_days": 22,
  "regime_filter": 0,
  "rs_filter": 1,
  "rs_lookback": 63
}
```

## Fold by fold

| Train | Test | Chosen params | Train edge/day | Test trades | Test avg/trade | Test win | Test edge/day | Default test edge/day |
|---|---|---|---|---|---|---|---|---|
| 2021-03..2023-03 | 2023-03..2023-09 | min_score=60, stop_atr=1.5, target_atr=4.0, trail_atr=3.0, regime_filter=0, rs_filter=0 | 0.0694% | 33 | 0.691% | 45.5% | 0.0648% | 0.0947% |
| 2021-09..2023-09 | 2023-09..2024-03 | min_score=60, stop_atr=2.0, target_atr=4.0, trail_atr=3.0, regime_filter=0, rs_filter=1 | 0.0509% | 30 | 0.743% | 46.7% | 0.0589% | -0.0149% |
| 2022-03..2024-03 | 2024-03..2024-09 | min_score=60, stop_atr=1.5, target_atr=4.0, trail_atr=0.0, regime_filter=0, rs_filter=1 | 0.1089% | 30 | 0.562% | 43.3% | 0.0491% | 0.0596% |
| 2022-09..2024-09 | 2024-09..2025-03 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | 0.1548% | 8 | -3.007% | 12.5% | -0.3487% | -0.8588% |
| 2023-03..2025-03 | 2025-03..2025-09 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | 0.1473% | 14 | -0.031% | 42.9% | -0.002% | 0.0487% |
| 2023-09..2025-09 | 2025-09..2026-03 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | 0.0863% | 21 | -0.157% | 42.9% | -0.0139% | 0.0844% |
| 2024-03..2026-03 | 2026-03..2026-09 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | 0.0449% | 16 | -1.853% | 31.2% | -0.1629% | -0.1405% |
| 2024-09..2026-09 | 2026-09..2026-12 | min_score=60, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=0, rs_filter=0 | -0.0474% | 14 | 2.305% | 50.0% | 0.2603% | 0.0573% |

## Caveats
- Survivorship bias: the stock list is today's large caps, which by definition survived. Real past results would have been somewhat worse.
- Fills assume you buy at the next open and your stop/target orders fill at their price; slippage on fast days can be worse.
- Past performance does not guarantee future results.

## Trend track (paper): 20/50 moving-average crossover

📈 **Trend track (20/50 crossover)** on unseen data since Feb 2023: 951 trades, win 38.5%, avg hold 42.5 days  
Edge vs NIFTY: +1.25%/month held (1st half +5.09%, 2nd half +0.37% per trade)  
₹40,000 → ₹87,200 typical (bad luck ₹78,208), max drawdown 13.2% · NIFTY 9.7%/yr  
✅ still holding up
