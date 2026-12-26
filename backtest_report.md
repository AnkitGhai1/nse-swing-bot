# Backtest report — 26 Dec 2026

**Decision:** Kept default rules — tuned rules did NOT pass: capital simulation agrees.

**Edge check:** passed (profitable on unseen data after costs).

History: ~6 years, 8 walk-forward folds (train on 2 years → test on the next 6 months the tuner never saw, then slide forward). Everything below is from the unseen test periods only.

## Trades you would actually have taken (unseen data, after 0.30% costs)

| Rules | Trades | Win rate | Avg/trade | Avg win / loss | Avg hold | Edge per day | Profit factor |
|---|---|---|---|---|---|---|---|
| Self-tuned | 151 | 40.4% | 0.385% | 6.74% / -3.92% | 12.4d | 0.0312% | 1.16 |
| Default | 154 | 42.9% | 0.282% | 5.5% / -3.63% | 11.1d | 0.0255% | 1.14 |

## Your capital, simulated (3 slots, live sizing rules, compounding, 3.8 years)

Median of 60 simulations with shuffled tie-breaks, plus the worst 10%.

| Rules | Typical result | Bad-luck result | CAGR | Max drawdown | Bad-luck drawdown | Trades taken |
|---|---|---|---|---|---|---|
| Self-tuned | ₹40,000 → ₹41,977 | ₹35,849 | 1.3% | 27.2% | 32.0% | 158 |
| Default | ₹40,000 → ₹44,094 | ₹38,998 | 2.7% | 15.6% | 22.1% | 159 |

## Do the upgrades help? (whole history, trades actually taken)

One switch changed at a time, everything else at defaults. Not walk-forward,
so read it as a sanity check, not proof.

| Variant | Trades | Win rate | Avg/trade | Edge per day | Profit factor |
|---|---|---|---|---|---|
| Default rules (all upgrades on) | 242 | 38.8% | -0.096% | -0.0093% | 0.96 |
| without market-regime filter | 444 | 41.7% | 0.527% | 0.056% | 1.22 |
| without relative-strength filter | 258 | 40.3% | -0.094% | -0.0101% | 0.96 |
| without trailing stop | 242 | 38.8% | -0.096% | -0.0093% | 0.96 |
| without sector cap (3 per sector allowed) | 246 | 40.2% | -0.005% | -0.0005% | 1.0 |

## Adoption checks

- ✅ enough trades
- ✅ profitable after costs
- ✅ profit factor > 1
- ✅ edge/day beats defaults by 10%+
- ❌ capital simulation agrees

## Overfitting check

- Edge per day in training windows: 0.0912%
- Edge per day in the unseen windows right after: -0.0469%
- Retention: -51% (70%+ is healthy; under ~40% means the tuner is mostly fitting noise)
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
| 2021-03..2023-03 | 2023-03..2023-09 | min_score=60, stop_atr=2.0, target_atr=4.0, trail_atr=3.0, regime_filter=0, rs_filter=1 | 0.0366% | 25 | 3.023% | 64.0% | 0.2184% | 0.1088% |
| 2021-09..2023-09 | 2023-09..2024-03 | min_score=60, stop_atr=2.0, target_atr=4.0, trail_atr=3.0, regime_filter=0, rs_filter=1 | 0.0458% | 33 | 0.587% | 39.4% | 0.0515% | 0.0524% |
| 2022-03..2024-03 | 2024-03..2024-09 | min_score=60, stop_atr=1.5, target_atr=4.0, trail_atr=3.0, regime_filter=0, rs_filter=1 | 0.1495% | 27 | 1.025% | 44.4% | 0.0833% | -0.0014% |
| 2022-09..2024-09 | 2024-09..2025-03 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | 0.2006% | 5 | -4.91% | 0.0% | -0.5456% | -0.5132% |
| 2023-03..2025-03 | 2025-03..2025-09 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | 0.1853% | 14 | -0.031% | 42.9% | -0.002% | 0.0649% |
| 2023-09..2025-09 | 2025-09..2026-03 | min_score=50, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=1, rs_filter=1 | 0.0974% | 17 | -1.527% | 23.5% | -0.1134% | 0.0229% |
| 2024-03..2026-03 | 2026-03..2026-09 | min_score=50, stop_atr=1.5, target_atr=4.0, trail_atr=2.0, regime_filter=1, rs_filter=1 | 0.0453% | 19 | -1.331% | 21.1% | -0.1462% | -0.0686% |
| 2024-09..2026-09 | 2026-09..2026-12 | min_score=60, stop_atr=2.0, target_atr=4.0, trail_atr=0.0, regime_filter=0, rs_filter=0 | -0.0309% | 11 | 1.073% | 54.5% | 0.0787% | 0.1325% |

## Caveats
- Survivorship bias: the stock list is today's large caps, which by definition survived. Real past results would have been somewhat worse.
- Fills assume you buy at the next open and your stop/target orders fill at their price; slippage on fast days can be worse.
- Past performance does not guarantee future results.

## Trend track (paper): 20/50 moving-average crossover

📈 **Trend track (20/50 crossover)** on unseen data since Feb 2023: 954 trades, win 38.4%, avg hold 42.4 days  
Edge vs NIFTY: +1.24%/month held (1st half +5.20%, 2nd half +0.34% per trade)  
₹40,000 → ₹84,627 typical (bad luck ₹73,310), max drawdown 14.1% · NIFTY 10.0%/yr  
✅ still holding up
