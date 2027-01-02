# Backtest report — 02 Jan 2027

**Decision:** Self-tuned rules adopted: beat defaults on unseen data (edge 0.050%/day vs 0.015%/day; typical capital ₹52,046 vs ₹43,983).

**Edge check:** passed (profitable on unseen data after costs).

History: ~6 years, 8 walk-forward folds (train on 2 years → test on the next 6 months the tuner never saw, then slide forward). Everything below is from the unseen test periods only.

## Trades you would actually have taken (unseen data, after 0.30% costs)

| Rules | Trades | Win rate | Avg/trade | Avg win / loss | Avg hold | Edge per day | Profit factor |
|---|---|---|---|---|---|---|---|
| Self-tuned | 166 | 42.8% | 0.577% | 6.95% / -4.19% | 11.5d | 0.0501% | 1.24 |
| Default | 154 | 42.2% | 0.17% | 5.5% / -3.73% | 11.1d | 0.0153% | 1.08 |

## Your capital, simulated (3 slots, live sizing rules, compounding, 3.8 years)

Median of 60 simulations with shuffled tie-breaks, plus the worst 10%.

| Rules | Typical result | Bad-luck result | CAGR | Max drawdown | Bad-luck drawdown | Trades taken |
|---|---|---|---|---|---|---|
| Self-tuned | ₹40,000 → ₹52,046 | ₹43,418 | 7.3% | 26.2% | 31.1% | 163 |
| Default | ₹40,000 → ₹43,983 | ₹38,589 | 2.6% | 16.9% | 23.1% | 160 |

## Do the upgrades help? (whole history, trades actually taken)

One switch changed at a time, everything else at defaults. Not walk-forward,
so read it as a sanity check, not proof.

| Variant | Trades | Win rate | Avg/trade | Edge per day | Profit factor |
|---|---|---|---|---|---|
| Default rules (all upgrades on) | 240 | 34.6% | -0.533% | -0.0522% | 0.8 |
| without market-regime filter | 454 | 40.7% | 0.327% | 0.0356% | 1.13 |
| without relative-strength filter | 262 | 35.9% | -0.5% | -0.0547% | 0.81 |
| without trailing stop | 240 | 34.6% | -0.533% | -0.0522% | 0.8 |
| without sector cap (3 per sector allowed) | 254 | 39.8% | 0.027% | 0.0028% | 1.01 |

## Adoption checks

- ✅ enough trades
- ✅ profitable after costs
- ✅ profit factor > 1
- ✅ edge/day beats defaults by 10%+
- ✅ capital simulation agrees

## Overfitting check

- Edge per day in training windows: 0.0767%
- Edge per day in the unseen windows right after: -0.0325%
- Retention: -42% (70%+ is healthy; under ~40% means the tuner is mostly fitting noise)
- Parameter changes between folds: 4 of 7 (frequent flipping = unstable, less trustworthy)

## Live parameters now in use

```json
{
  "min_score": 60,
  "rsi_low": 45,
  "rsi_high": 65,
  "vol_mult": 1.2,
  "near_high_pct": 0.97,
  "stop_atr": 2.0,
  "target_atr": 4.0,
  "trail_atr": 0.0,
  "max_hold_days": 22,
  "regime_filter": 0,
  "rs_filter": 0,
  "rs_lookback": 63
}
```

## Fold by fold

| Train | Test | Chosen params | Train edge/day | Test trades | Test avg/trade | Test win | Test edge/day | Default test edge/day |
|---|---|---|---|---|---|---|---|---|
| 2021-03..2023-03 | 2023-03..2023-09 | min_score=60, stop_atr=1.5, target_atr=4.0, trail_atr=3.0, regime_filter=0, rs_filter=0 | 0.0664% | 30 | 0.964% | 53.3% | 0.0826% | 0.0655% |
| 2021-09..2023-09 | 2023-09..2024-03 | min_score=60, stop_atr=1.5, target_atr=4.0, trail_atr=3.0, regime_filter=0, rs_filter=1 | 0.081% | 41 | 1.606% | 48.8% | 0.1799% | 0.0324% |
| 2022-03..2024-03 | 2024-03..2024-09 | min_score=60, stop_atr=1.5, target_atr=4.0, trail_atr=0.0, regime_filter=0, rs_filter=1 | 0.1574% | 32 | 0.8% | 34.4% | 0.0672% | -0.068% |
| 2022-09..2024-09 | 2024-09..2025-03 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | 0.1483% | 5 | -5.056% | 0.0% | -0.6166% | -1.1698% |
| 2023-03..2025-03 | 2025-03..2025-09 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | 0.1411% | 17 | -0.275% | 41.2% | -0.0193% | 0.0625% |
| 2023-09..2025-09 | 2025-09..2026-03 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | 0.0791% | 13 | -0.117% | 38.5% | -0.0078% | 0.0132% |
| 2024-03..2026-03 | 2026-03..2026-09 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | 0.0137% | 15 | -0.641% | 46.7% | -0.0525% | -0.0699% |
| 2024-09..2026-09 | 2026-09..2027-01 | min_score=60, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=0, rs_filter=0 | -0.0736% | 13 | 1.263% | 38.5% | 0.1066% | 0.3424% |

## Caveats
- Survivorship bias: the stock list is today's large caps, which by definition survived. Real past results would have been somewhat worse.
- Fills assume you buy at the next open and your stop/target orders fill at their price; slippage on fast days can be worse.
- Past performance does not guarantee future results.

## Trend track (paper): 20/50 moving-average crossover

📈 **Trend track (20/50 crossover)** on unseen data since Mar 2023: 956 trades, win 38.0%, avg hold 42.2 days  
Edge vs NIFTY: +1.20%/month held (1st half +4.97%, 2nd half +0.38% per trade)  
₹40,000 → ₹76,924 typical (bad luck ₹63,941), max drawdown 12.9% · NIFTY 10.4%/yr  
✅ still holding up
