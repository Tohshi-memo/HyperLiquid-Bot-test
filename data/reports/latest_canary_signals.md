# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T06:52:32.185296+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.069` n `13`; crypto_alt avg `-0.0729` n `240`; crypto_major avg `0.0168` n `8`; equity avg `0.1351` n `169`; fx avg `-0.0105` n `6`; index avg `0.0144` n `27`; metal avg `0.0191` n `21`; unknown avg `0.0526` n `1279`
- 1h: commodity avg `-0.0613` n `13`; crypto_alt avg `0.2272` n `240`; crypto_major avg `0.4736` n `8`; equity avg `0.4837` n `169`; fx avg `-0.01` n `6`; index avg `0.0387` n `27`; metal avg `0.0409` n `21`; unknown avg `0.1194` n `1219`
- 4h: commodity avg `0.1126` n `13`; crypto_alt avg `-0.0523` n `240`; crypto_major avg `-0.1478` n `8`; equity avg `-0.2592` n `169`; fx avg `0.0349` n `6`; index avg `-0.0366` n `27`; metal avg `-0.0929` n `21`; unknown avg `-0.1071` n `1203`
- 24h: commodity avg `0.2463` n `13`; crypto_alt avg `-0.4` n `240`; crypto_major avg `-0.7463` n `8`; equity avg `-0.7753` n `169`; fx avg `-0.0327` n `6`; index avg `-0.0446` n `27`; metal avg `-0.3067` n `21`; unknown avg `835.9608` n `1024`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1578`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1305`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1107`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1051`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
