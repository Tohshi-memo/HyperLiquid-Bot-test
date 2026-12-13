# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T04:22:26.863939+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0005` n `13`; crypto_alt avg `0.0511` n `240`; crypto_major avg `-0.0077` n `8`; equity avg `-0.0128` n `169`; fx avg `-0.0026` n `6`; index avg `0.0038` n `27`; metal avg `-0.0013` n `21`; unknown avg `-0.0577` n `1270`
- 1h: commodity avg `-0.0013` n `13`; crypto_alt avg `-0.1948` n `240`; crypto_major avg `0.0585` n `8`; equity avg `-0.0213` n `169`; fx avg `-0.0066` n `6`; index avg `0.011` n `27`; metal avg `-0.0092` n `21`; unknown avg `-0.2121` n `1248`
- 4h: commodity avg `0.008` n `13`; crypto_alt avg `0.0591` n `240`; crypto_major avg `0.5129` n `8`; equity avg `0.1116` n `169`; fx avg `-0.0093` n `6`; index avg `0.0145` n `27`; metal avg `0.0253` n `21`; unknown avg `0.5525` n `1244`
- 24h: commodity avg `0.068` n `13`; crypto_alt avg `-0.2992` n `240`; crypto_major avg `0.7555` n `8`; equity avg `0.3283` n `169`; fx avg `0.0072` n `6`; index avg `0.0071` n `27`; metal avg `0.0077` n `21`; unknown avg `110.3227` n `1095`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1561`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1292`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1024`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
