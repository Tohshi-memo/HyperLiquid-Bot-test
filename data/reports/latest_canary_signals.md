# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T05:37:30.223224+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0313` n `13`; crypto_alt avg `-0.095` n `240`; crypto_major avg `-0.0775` n `8`; equity avg `-0.1893` n `169`; fx avg `0.0052` n `6`; index avg `-0.0301` n `27`; metal avg `-0.0165` n `21`; unknown avg `6.8` n `1278`
- 1h: commodity avg `-0.052` n `13`; crypto_alt avg `-0.0889` n `240`; crypto_major avg `0.2035` n `8`; equity avg `0.2197` n `169`; fx avg `0.0008` n `6`; index avg `-0.0001` n `27`; metal avg `0.0221` n `21`; unknown avg `5.2019` n `1264`
- 4h: commodity avg `-0.0644` n `13`; crypto_alt avg `1.1115` n `240`; crypto_major avg `1.2857` n `8`; equity avg `2.5717` n `169`; fx avg `-0.0644` n `6`; index avg `0.2583` n `27`; metal avg `0.185` n `21`; unknown avg `1.7159` n `1246`
- 24h: commodity avg `-0.2106` n `13`; crypto_alt avg `1.5552` n `240`; crypto_major avg `1.7534` n `8`; equity avg `0.7702` n `169`; fx avg `0.1089` n `6`; index avg `-0.0304` n `27`; metal avg `0.0388` n `21`; unknown avg `45.2392` n `1123`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1652`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1608`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1564`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1487`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1383`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1261`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1209`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.12`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
