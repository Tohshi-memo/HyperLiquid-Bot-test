# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T19:37:25.776340+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0033` n `13`; crypto_alt avg `0.1334` n `240`; crypto_major avg `0.0867` n `8`; equity avg `0.0026` n `169`; fx avg `0.0031` n `6`; index avg `0.0008` n `27`; metal avg `0.0095` n `21`; unknown avg `19.0635` n `1263`
- 1h: commodity avg `0.0037` n `13`; crypto_alt avg `-0.2536` n `240`; crypto_major avg `-0.0426` n `8`; equity avg `0.0455` n `169`; fx avg `0.0098` n `6`; index avg `-0.0026` n `27`; metal avg `0.0191` n `21`; unknown avg `202.5321` n `1249`
- 4h: commodity avg `-0.0438` n `13`; crypto_alt avg `-0.7435` n `240`; crypto_major avg `-0.5177` n `8`; equity avg `0.2633` n `169`; fx avg `0.0246` n `6`; index avg `0.0395` n `27`; metal avg `0.0502` n `21`; unknown avg `42.4975` n `1199`
- 24h: commodity avg `0.1047` n `13`; crypto_alt avg `5.9286` n `240`; crypto_major avg `7.3639` n `8`; equity avg `2.1601` n `169`; fx avg `0.0701` n `6`; index avg `0.1567` n `27`; metal avg `0.1858` n `21`; unknown avg `215.1268` n `1071`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1365`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1296`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0758`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0758`, n `668`, weak_sample_signal
