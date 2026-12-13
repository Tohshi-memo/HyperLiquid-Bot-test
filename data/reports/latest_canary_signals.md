# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T07:22:30.825376+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0126` n `13`; crypto_alt avg `-0.066` n `240`; crypto_major avg `0.1156` n `8`; equity avg `0.0295` n `169`; fx avg `-0.0023` n `6`; index avg `0.0018` n `27`; metal avg `0.0022` n `21`; unknown avg `-0.0725` n `1276`
- 1h: commodity avg `-0.0226` n `13`; crypto_alt avg `0.0282` n `240`; crypto_major avg `-0.0232` n `8`; equity avg `0.0215` n `169`; fx avg `-0.0055` n `6`; index avg `-0.0012` n `27`; metal avg `-0.0103` n `21`; unknown avg `0.1581` n `1258`
- 4h: commodity avg `0.0099` n `13`; crypto_alt avg `0.6527` n `240`; crypto_major avg `1.1519` n `8`; equity avg `0.3649` n `169`; fx avg `-0.0072` n `6`; index avg `0.0527` n `27`; metal avg `0.0069` n `21`; unknown avg `165.3998` n `1212`
- 24h: commodity avg `0.1489` n `13`; crypto_alt avg `0.8821` n `240`; crypto_major avg `1.3677` n `8`; equity avg `0.5478` n `169`; fx avg `0.0064` n `6`; index avg `0.0345` n `27`; metal avg `0.0141` n `21`; unknown avg `112.0133` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1539`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1395`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1101`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.105`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0886`, n `668`, weak_sample_signal
