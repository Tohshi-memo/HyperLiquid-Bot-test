# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T13:07:35.206244+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0423` n `13`; crypto_alt avg `-0.0223` n `240`; crypto_major avg `-0.3463` n `8`; equity avg `-0.1849` n `169`; fx avg `-0.0149` n `6`; index avg `-0.0104` n `27`; metal avg `-0.1327` n `21`; unknown avg `0.4029` n `1261`
- 1h: commodity avg `-0.0365` n `13`; crypto_alt avg `0.2558` n `240`; crypto_major avg `0.0683` n `8`; equity avg `-0.1656` n `169`; fx avg `-0.0134` n `6`; index avg `0.0025` n `27`; metal avg `0.1029` n `21`; unknown avg `0.4539` n `1257`
- 4h: commodity avg `-0.2095` n `13`; crypto_alt avg `-0.2175` n `240`; crypto_major avg `-0.2405` n `8`; equity avg `-0.3819` n `169`; fx avg `-0.0276` n `6`; index avg `-0.0241` n `27`; metal avg `0.145` n `21`; unknown avg `1.5052` n `1251`
- 24h: commodity avg `0.0243` n `13`; crypto_alt avg `-0.4964` n `240`; crypto_major avg `-0.8468` n `8`; equity avg `-1.0119` n `169`; fx avg `-0.0277` n `6`; index avg `-0.0662` n `27`; metal avg `-0.4325` n `21`; unknown avg `1.0943` n `1017`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1604`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1153`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1067`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1067`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1049`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
