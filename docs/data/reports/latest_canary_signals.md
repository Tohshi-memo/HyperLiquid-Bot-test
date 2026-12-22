# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T16:22:42.080947+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0784` n `13`; crypto_alt avg `-0.5332` n `240`; crypto_major avg `-0.2497` n `8`; equity avg `-0.2199` n `188`; fx avg `-0.0185` n `6`; index avg `-0.0267` n `27`; metal avg `-0.112` n `21`; unknown avg `4.0654` n `1368`
- 1h: commodity avg `0.0334` n `13`; crypto_alt avg `-0.1759` n `240`; crypto_major avg `-0.0451` n `8`; equity avg `-0.863` n `188`; fx avg `-0.0262` n `6`; index avg `-0.064` n `27`; metal avg `-0.1799` n `21`; unknown avg `3.6412` n `1332`
- 4h: commodity avg `0.2261` n `13`; crypto_alt avg `-0.6805` n `240`; crypto_major avg `-0.4265` n `8`; equity avg `-0.7411` n `188`; fx avg `-0.0433` n `6`; index avg `-0.0221` n `27`; metal avg `0.0359` n `21`; unknown avg `2.3923` n `1328`
- 24h: commodity avg `1.0391` n `13`; crypto_alt avg `-1.1566` n `240`; crypto_major avg `-0.746` n `8`; equity avg `-2.5577` n `188`; fx avg `0.0344` n `6`; index avg `-0.2157` n `27`; metal avg `-0.3006` n `21`; unknown avg `0.2665` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1268`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1256`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0771`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0699`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0655`, n `668`, weak_sample_signal
