# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T02:52:29.264083+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0114` n `13`; crypto_alt avg `0.1147` n `239`; crypto_major avg `0.1737` n `8`; equity avg `0.1131` n `168`; fx avg `0.0012` n `6`; index avg `0.0104` n `27`; metal avg `0.015` n `20`; unknown avg `1.4679` n `1264`
- 1h: commodity avg `-0.0123` n `13`; crypto_alt avg `-0.1317` n `239`; crypto_major avg `0.083` n `8`; equity avg `0.2008` n `168`; fx avg `0.0013` n `6`; index avg `0.0268` n `27`; metal avg `0.0118` n `20`; unknown avg `0.2418` n `1256`
- 4h: commodity avg `-0.0851` n `13`; crypto_alt avg `-0.2566` n `239`; crypto_major avg `-0.1466` n `8`; equity avg `0.2738` n `168`; fx avg `0.0029` n `6`; index avg `0.0196` n `27`; metal avg `0.0185` n `20`; unknown avg `2.3152` n `1238`
- 24h: commodity avg `0.0756` n `13`; crypto_alt avg `-3.1878` n `239`; crypto_major avg `-1.4053` n `8`; equity avg `0.0855` n `168`; fx avg `0.0134` n `6`; index avg `0.0001` n `27`; metal avg `-0.0127` n `20`; unknown avg `0.6509` n `1059`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1678`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1515`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1347`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.132`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1008`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0998`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
