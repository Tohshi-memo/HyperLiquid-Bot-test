# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T17:37:40.282114+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0206` n `13`; crypto_alt avg `0.0723` n `240`; crypto_major avg `-0.0065` n `8`; equity avg `-0.038` n `198`; fx avg `0.0065` n `6`; index avg `-0.0082` n `27`; metal avg `-0.0242` n `21`; unknown avg `0.901` n `1368`
- 1h: commodity avg `0.1099` n `13`; crypto_alt avg `-0.1443` n `240`; crypto_major avg `-0.08` n `8`; equity avg `-0.03` n `198`; fx avg `0.0064` n `6`; index avg `-0.0121` n `27`; metal avg `-0.0201` n `21`; unknown avg `1.2579` n `1348`
- 4h: commodity avg `0.0079` n `13`; crypto_alt avg `0.8856` n `240`; crypto_major avg `1.0385` n `8`; equity avg `0.6319` n `198`; fx avg `0.0289` n `6`; index avg `0.0393` n `27`; metal avg `-0.051` n `21`; unknown avg `1.7241` n `1332`
- 24h: commodity avg `-0.3821` n `13`; crypto_alt avg `3.4534` n `240`; crypto_major avg `4.0636` n `8`; equity avg `2.1073` n `197`; fx avg `0.0887` n `6`; index avg `0.1425` n `27`; metal avg `0.4108` n `21`; unknown avg `26.9985` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1343`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1313`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0682`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
