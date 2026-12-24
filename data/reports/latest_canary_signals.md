# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T17:22:35.473390+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0766` n `13`; crypto_alt avg `-0.081` n `240`; crypto_major avg `-0.2513` n `8`; equity avg `-0.1108` n `198`; fx avg `-0.0005` n `6`; index avg `-0.0107` n `27`; metal avg `0.003` n `21`; unknown avg `1.8722` n `1368`
- 1h: commodity avg `0.1197` n `13`; crypto_alt avg `-0.1997` n `240`; crypto_major avg `-0.2633` n `8`; equity avg `-0.0812` n `198`; fx avg `-0.0154` n `6`; index avg `-0.0121` n `27`; metal avg `-0.0191` n `21`; unknown avg `3.4925` n `1344`
- 4h: commodity avg `0.0527` n `13`; crypto_alt avg `0.7517` n `240`; crypto_major avg `1.1955` n `8`; equity avg `0.6971` n `198`; fx avg `0.0279` n `6`; index avg `0.0516` n `27`; metal avg `0.0188` n `21`; unknown avg `3.2035` n `1332`
- 24h: commodity avg `-0.3919` n `13`; crypto_alt avg `3.4753` n `240`; crypto_major avg `4.1508` n `8`; equity avg `2.3208` n `197`; fx avg `0.0717` n `6`; index avg `0.1574` n `27`; metal avg `0.4165` n `21`; unknown avg `26.6542` n `1071`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1356`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1292`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1077`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1069`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0703`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
