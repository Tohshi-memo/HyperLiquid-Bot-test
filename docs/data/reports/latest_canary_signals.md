# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T22:22:28.783305+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0052` n `13`; crypto_alt avg `0.4407` n `240`; crypto_major avg `0.8341` n `8`; equity avg `0.1158` n `198`; fx avg `-0.0033` n `6`; index avg `0.0082` n `27`; metal avg `0.0218` n `21`; unknown avg `1.7691` n `1366`
- 1h: commodity avg `-0.0141` n `13`; crypto_alt avg `0.9288` n `240`; crypto_major avg `1.3086` n `8`; equity avg `0.2402` n `198`; fx avg `0.0054` n `6`; index avg `0.0126` n `27`; metal avg `0.0266` n `21`; unknown avg `7.8165` n `1336`
- 4h: commodity avg `-0.0574` n `13`; crypto_alt avg `0.3017` n `240`; crypto_major avg `0.626` n `8`; equity avg `0.3157` n `198`; fx avg `-0.0202` n `6`; index avg `0.0216` n `27`; metal avg `0.0377` n `21`; unknown avg `1.4221` n `1188`
- 24h: commodity avg `-0.6433` n `13`; crypto_alt avg `2.0079` n `240`; crypto_major avg `2.4889` n `8`; equity avg `0.3884` n `197`; fx avg `0.0668` n `6`; index avg `-0.0605` n `27`; metal avg `0.2672` n `21`; unknown avg `22.6241` n `1091`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1316`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1304`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1107`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0585`, n `668`, weak_sample_signal
