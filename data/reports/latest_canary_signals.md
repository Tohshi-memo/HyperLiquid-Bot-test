# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T19:52:39.191027+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0091` n `13`; crypto_alt avg `0.0064` n `240`; crypto_major avg `0.0129` n `8`; equity avg `-0.0014` n `212`; fx avg `-0.0012` n `6`; index avg `0.0` n `27`; metal avg `0.0026` n `21`; unknown avg `8.3355` n `1505`
- 1h: commodity avg `0.0479` n `13`; crypto_alt avg `-0.027` n `240`; crypto_major avg `-0.0616` n `8`; equity avg `-0.0265` n `212`; fx avg `0.004` n `6`; index avg `0.0007` n `27`; metal avg `-0.0217` n `21`; unknown avg `6.7477` n `1481`
- 4h: commodity avg `0.248` n `13`; crypto_alt avg `0.0232` n `240`; crypto_major avg `0.3052` n `8`; equity avg `-0.057` n `212`; fx avg `0.0039` n `6`; index avg `0.0102` n `27`; metal avg `0.0151` n `21`; unknown avg `9.5335` n `1411`
- 24h: commodity avg `0.081` n `13`; crypto_alt avg `1.9131` n `240`; crypto_major avg `1.0704` n `8`; equity avg `0.4362` n `212`; fx avg `0.0365` n `6`; index avg `0.0506` n `27`; metal avg `-0.0596` n `21`; unknown avg `0.2697` n `1052`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1439`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1422`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1414`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1312`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.125`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1248`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1211`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
