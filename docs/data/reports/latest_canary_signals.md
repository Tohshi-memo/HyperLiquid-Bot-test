# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T08:37:35.702752+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0621` n `13`; crypto_alt avg `0.0451` n `240`; crypto_major avg `-0.0197` n `8`; equity avg `-0.0559` n `209`; fx avg `0.001` n `6`; index avg `-0.0136` n `27`; metal avg `-0.0339` n `21`; unknown avg `0.1995` n `1507`
- 1h: commodity avg `0.1263` n `13`; crypto_alt avg `-0.0882` n `240`; crypto_major avg `-0.3126` n `8`; equity avg `-0.0971` n `209`; fx avg `-0.0093` n `6`; index avg `-0.0235` n `27`; metal avg `-0.0298` n `21`; unknown avg `0.0937` n `1439`
- 4h: commodity avg `0.102` n `13`; crypto_alt avg `-0.3118` n `240`; crypto_major avg `-0.1675` n `8`; equity avg `-0.5794` n `209`; fx avg `-0.0331` n `6`; index avg `-0.0686` n `27`; metal avg `-0.2784` n `21`; unknown avg `2.5252` n `1404`
- 24h: commodity avg `0.5075` n `13`; crypto_alt avg `2.1531` n `240`; crypto_major avg `2.9261` n `8`; equity avg `-0.7565` n `209`; fx avg `-0.0971` n `6`; index avg `-0.1718` n `27`; metal avg `0.8868` n `21`; unknown avg `16.143` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1681`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1643`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1401`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1342`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0994`, n `668`, weak_sample_signal
