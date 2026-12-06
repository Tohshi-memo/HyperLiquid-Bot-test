# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T20:07:27.176316+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0075` n `13`; crypto_alt avg `0.0352` n `240`; crypto_major avg `0.0048` n `8`; equity avg `0.0209` n `169`; fx avg `0.0035` n `6`; index avg `0.0015` n `27`; metal avg `0.0009` n `21`; unknown avg `6.887` n `1237`
- 1h: commodity avg `-0.0053` n `13`; crypto_alt avg `0.4334` n `240`; crypto_major avg `0.6336` n `8`; equity avg `0.2032` n `169`; fx avg `0.0109` n `6`; index avg `0.0142` n `27`; metal avg `0.0199` n `21`; unknown avg `0.0533` n `1223`
- 4h: commodity avg `-0.029` n `13`; crypto_alt avg `-0.3522` n `240`; crypto_major avg `0.3859` n `8`; equity avg `0.5318` n `169`; fx avg `0.0348` n `6`; index avg `0.0548` n `27`; metal avg `0.0642` n `21`; unknown avg `54.9291` n `1197`
- 24h: commodity avg `0.104` n `13`; crypto_alt avg `5.6284` n `240`; crypto_major avg `7.2427` n `8`; equity avg `2.1811` n `169`; fx avg `0.0745` n `6`; index avg `0.1653` n `27`; metal avg `0.1958` n `21`; unknown avg `29.5431` n `1059`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1343`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1319`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1167`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0943`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0729`, n `668`, weak_sample_signal
