# Backtest report — 13 Dec 2026

**Decision:** Kept default rules — tuned rules did NOT pass: edge/day beats defaults by 10%+.

**Edge check:** passed (profitable on unseen data after costs).

History: ~6 years, 8 walk-forward folds (train on 2 years → test on the next 6 months the tuner never saw, then slide forward). Everything below is from the unseen test periods only.

## Trades you would actually have taken (unseen data, after 0.30% costs)

| Rules | Trades | Win rate | Avg/trade | Avg win / loss | Avg hold | Edge per day | Profit factor |
|---|---|---|---|---|---|---|---|
| Self-tuned | 191 | 41.4% | 0.346% | 6.68% / -4.12% | 11.6d | 0.0297% | 1.14 |
| Default | 145 | 42.8% | 0.414% | 5.92% / -3.7% | 11.2d | 0.0368% | 1.2 |

## Your capital, simulated (3 slots, live sizing rules, compounding, 3.8 years)

Median of 60 simulations with shuffled tie-breaks, plus the worst 10%.

| Rules | Typical result | Bad-luck result | CAGR | Max drawdown | Bad-luck drawdown | Trades taken |
|---|---|---|---|---|---|---|
| Self-tuned | ₹40,000 → ₹52,032 | ₹40,878 | 7.3% | 35.2% | 40.2% | 184 |
| Default | ₹40,000 → ₹44,228 | ₹38,234 | 3.0% | 15.5% | 20.0% | 156 |

## Do the upgrades help? (whole history, trades actually taken)

One switch changed at a time, everything else at defaults. Not walk-forward,
so read it as a sanity check, not proof.

| Variant | Trades | Win rate | Avg/trade | Edge per day | Profit factor |
|---|---|---|---|---|---|
| Default rules (all upgrades on) | 235 | 40.0% | 0.132% | 0.0127% | 1.05 |
| without market-regime filter | 433 | 39.7% | 0.213% | 0.0221% | 1.09 |
| without relative-strength filter | 266 | 38.7% | -0.11% | -0.0124% | 0.96 |
| without trailing stop | 235 | 40.0% | 0.132% | 0.0127% | 1.05 |
| without sector cap (3 per sector allowed) | 238 | 39.9% | 0.027% | 0.0027% | 1.01 |

## Adoption checks

- ✅ enough trades
- ✅ profitable after costs
- ✅ profit factor > 1
- ❌ edge/day beats defaults by 10%+
- ✅ capital simulation agrees

## Overfitting check

- Edge per day in training windows: 0.0558%
- Edge per day in the unseen windows right after: 0.0183%
- Retention: 33% (70%+ is healthy; under ~40% means the tuner is mostly fitting noise)
- Parameter changes between folds: 4 of 7 (frequent flipping = unstable, less trustworthy)

## Live parameters now in use

```json
{
  "min_score": 60,
  "rsi_low": 45,
  "rsi_high": 65,
  "vol_mult": 1.2,
  "near_high_pct": 0.97,
  "stop_atr": 1.5,
  "target_atr": 3.0,
  "trail_atr": 0.0,
  "max_hold_days": 22,
  "regime_filter": 1,
  "rs_filter": 1,
  "rs_lookback": 63
}
```

## Fold by fold

| Train | Test | Chosen params | Train edge/day | Test trades | Test avg/trade | Test win | Test edge/day | Default test edge/day |
|---|---|---|---|---|---|---|---|---|
| 2021-03..2023-03 | 2023-03..2023-09 | min_score=70, stop_atr=2.0, target_atr=4.0, trail_atr=3.0, regime_filter=0, rs_filter=0 | 0.0595% | 26 | 1.771% | 53.8% | 0.1315% | 0.1586% |
| 2021-09..2023-09 | 2023-09..2024-03 | min_score=60, stop_atr=1.5, target_atr=4.0, trail_atr=3.0, regime_filter=0, rs_filter=1 | 0.0231% | 40 | 1.277% | 35.0% | 0.1498% | 0.032% |
| 2022-03..2024-03 | 2024-03..2024-09 | min_score=60, stop_atr=1.5, target_atr=4.0, trail_atr=3.0, regime_filter=0, rs_filter=1 | 0.0922% | 33 | 0.169% | 39.4% | 0.0153% | 0.0935% |
| 2022-09..2024-09 | 2024-09..2025-03 | min_score=60, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=0, rs_filter=1 | 0.0646% | 31 | -0.072% | 45.2% | -0.0058% | -0.2085% |
| 2023-03..2025-03 | 2025-03..2025-09 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | 0.1246% | 14 | -0.031% | 42.9% | -0.002% | 0.0217% |
| 2023-09..2025-09 | 2025-09..2026-03 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | 0.0604% | 18 | -0.447% | 33.3% | -0.0368% | -0.0042% |
| 2024-03..2026-03 | 2026-03..2026-09 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | 0.0207% | 17 | -2.731% | 23.5% | -0.2393% | -0.1036% |
| 2024-09..2026-09 | 2026-09..2026-12 | min_score=60, stop_atr=2.0, target_atr=3.0, trail_atr=0.0, regime_filter=0, rs_filter=0 | 0.0016% | 12 | 1.705% | 66.7% | 0.1337% | None% |

## Caveats
- Survivorship bias: the stock list is today's large caps, which by definition survived. Real past results would have been somewhat worse.
- Fills assume you buy at the next open and your stop/target orders fill at their price; slippage on fast days can be worse.
- Past performance does not guarantee future results.

## Trend track (paper): 20/50 moving-average crossover

📈 **Trend track (20/50 crossover)** on unseen data since Feb 2023: 951 trades, win 38.5%, avg hold 42.5 days  
Edge vs NIFTY: +1.24%/month held (1st half +5.07%, 2nd half +0.33% per trade)  
₹40,000 → ₹70,822 typical (bad luck ₹57,120), max drawdown 13.1% · NIFTY 10.1%/yr  
✅ still holding up
