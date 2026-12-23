# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T16:30:38.781516+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0001` n `13`; crypto_alt avg `0.0046` n `240`; crypto_major avg `-0.0277` n `8`; equity avg `0.0756` n `196`; fx avg `0.007` n `6`; index avg `-0.0005` n `27`; metal avg `0.0387` n `21`; unknown avg `0.0604` n `1366`
- 1h: commodity avg `0.1089` n `13`; crypto_alt avg `0.418` n `240`; crypto_major avg `0.6233` n `8`; equity avg `0.4613` n `196`; fx avg `0.0181` n `6`; index avg `0.025` n `27`; metal avg `0.1197` n `21`; unknown avg `0.7578` n `1332`
- 4h: commodity avg `-0.1131` n `13`; crypto_alt avg `-0.4882` n `240`; crypto_major avg `-0.9095` n `8`; equity avg `0.333` n `196`; fx avg `0.0044` n `6`; index avg `0.0175` n `27`; metal avg `-0.0092` n `21`; unknown avg `94.4173` n `1336`
- 24h: commodity avg `-0.7962` n `13`; crypto_alt avg `2.1397` n `240`; crypto_major avg `2.0682` n `8`; equity avg `0.8896` n `194`; fx avg `-0.0289` n `6`; index avg `0.1123` n `27`; metal avg `0.0849` n `21`; unknown avg `3.5163` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1567`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1259`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0557`, n `668`, weak_sample_signal
