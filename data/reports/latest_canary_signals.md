# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T19:31:15.830587+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.004` n `13`; crypto_alt avg `0.1958` n `240`; crypto_major avg `0.2555` n `8`; equity avg `-0.0011` n `169`; fx avg `0.0017` n `6`; index avg `0.0001` n `27`; metal avg `0.0114` n `21`; unknown avg `0.191` n `1261`
- 1h: commodity avg `0.0044` n `13`; crypto_alt avg `-0.1911` n `240`; crypto_major avg `0.1263` n `8`; equity avg `0.0418` n `169`; fx avg `0.0084` n `6`; index avg `-0.0033` n `27`; metal avg `0.0211` n `21`; unknown avg `202.7689` n `1247`
- 4h: commodity avg `-0.043` n `13`; crypto_alt avg `-0.6815` n `240`; crypto_major avg `-0.3487` n `8`; equity avg `0.2595` n `169`; fx avg `0.0232` n `6`; index avg `0.0388` n `27`; metal avg `0.0522` n `21`; unknown avg `42.316` n `1199`
- 24h: commodity avg `0.1054` n `13`; crypto_alt avg `5.9949` n `240`; crypto_major avg `7.5453` n `8`; equity avg `2.1564` n `169`; fx avg `0.0687` n `6`; index avg `0.156` n `27`; metal avg `0.1878` n `21`; unknown avg `215.0491` n `1071`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1367`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1296`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0758`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0758`, n `668`, weak_sample_signal
