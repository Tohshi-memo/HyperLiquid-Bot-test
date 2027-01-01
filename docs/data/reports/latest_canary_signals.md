# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T19:37:28.731655+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0534` n `13`; crypto_alt avg `0.0746` n `240`; crypto_major avg `0.0836` n `8`; equity avg `0.0106` n `212`; fx avg `0.0026` n `6`; index avg `-0.0006` n `27`; metal avg `-0.0212` n `21`; unknown avg `4.0131` n `1505`
- 1h: commodity avg `0.0702` n `13`; crypto_alt avg `-0.0261` n `240`; crypto_major avg `-0.0379` n `8`; equity avg `-0.0138` n `212`; fx avg `0.0026` n `6`; index avg `-0.0011` n `27`; metal avg `-0.0147` n `21`; unknown avg `1.1767` n `1481`
- 4h: commodity avg `0.2441` n `13`; crypto_alt avg `0.0173` n `240`; crypto_major avg `0.3158` n `8`; equity avg `-0.0464` n `212`; fx avg `0.0073` n `6`; index avg `0.013` n `27`; metal avg `0.0232` n `21`; unknown avg `22.0913` n `1411`
- 24h: commodity avg `0.1065` n `13`; crypto_alt avg `1.9006` n `240`; crypto_major avg `1.1444` n `8`; equity avg `0.5543` n `212`; fx avg `0.0364` n `6`; index avg `0.0641` n `27`; metal avg `-0.0685` n `21`; unknown avg `0.5733` n `1052`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1433`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1424`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1417`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1316`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1252`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1243`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
