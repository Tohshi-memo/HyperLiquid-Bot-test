# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T16:49:31.886777+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0029` n `13`; crypto_alt avg `-0.0167` n `240`; crypto_major avg `-0.014` n `8`; equity avg `-0.0194` n `212`; fx avg `-0.0007` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0012` n `21`; unknown avg `0.7717` n `1507`
- 1h: commodity avg `-0.0004` n `13`; crypto_alt avg `0.2753` n `240`; crypto_major avg `0.1527` n `8`; equity avg `-0.0898` n `212`; fx avg `0.0057` n `6`; index avg `0.0009` n `27`; metal avg `0.0157` n `21`; unknown avg `4.3434` n `1465`
- 4h: commodity avg `-0.039` n `13`; crypto_alt avg `0.2155` n `240`; crypto_major avg `0.1127` n `8`; equity avg `-0.1203` n `212`; fx avg `0.0146` n `6`; index avg `-0.035` n `27`; metal avg `0.0114` n `21`; unknown avg `6.3821` n `1463`
- 24h: commodity avg `0.0094` n `13`; crypto_alt avg `2.3013` n `240`; crypto_major avg `1.4103` n `8`; equity avg `0.4244` n `212`; fx avg `0.0341` n `6`; index avg `0.0127` n `27`; metal avg `-0.0628` n `21`; unknown avg `0.3686` n `1060`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1484`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1437`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.139`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1382`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1264`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1256`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1224`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
