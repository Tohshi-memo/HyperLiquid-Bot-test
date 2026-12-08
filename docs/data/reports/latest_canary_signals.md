# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T02:37:25.295052+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0181` n `13`; crypto_alt avg `0.1914` n `240`; crypto_major avg `0.4406` n `8`; equity avg `0.4551` n `169`; fx avg `0.0109` n `6`; index avg `0.0693` n `27`; metal avg `0.0754` n `21`; unknown avg `0.527` n `1272`
- 1h: commodity avg `0.0031` n `13`; crypto_alt avg `0.674` n `240`; crypto_major avg `0.7911` n `8`; equity avg `1.357` n `169`; fx avg `0.0062` n `6`; index avg `0.1763` n `27`; metal avg `0.1685` n `21`; unknown avg `1.7174` n `1254`
- 4h: commodity avg `-0.0524` n `13`; crypto_alt avg `0.3868` n `240`; crypto_major avg `-0.1794` n `8`; equity avg `0.9204` n `169`; fx avg `0.0129` n `6`; index avg `0.1169` n `27`; metal avg `0.1833` n `21`; unknown avg `0.2551` n `1242`
- 24h: commodity avg `-1.1282` n `13`; crypto_alt avg `0.5532` n `240`; crypto_major avg `-1.4394` n `8`; equity avg `2.0721` n `169`; fx avg `0.0159` n `6`; index avg `-0.0194` n `27`; metal avg `0.0272` n `21`; unknown avg `177.4896` n `1004`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1542`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1289`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1236`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1117`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1046`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0956`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0942`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0886`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
