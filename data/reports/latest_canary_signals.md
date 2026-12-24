# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T07:08:16.251630+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0422` n `13`; crypto_alt avg `0.0801` n `240`; crypto_major avg `0.2038` n `8`; equity avg `0.0401` n `196`; fx avg `0.0074` n `6`; index avg `0.0061` n `27`; metal avg `-0.0239` n `21`; unknown avg `0.9092` n `1346`
- 1h: commodity avg `-0.0405` n `13`; crypto_alt avg `0.0173` n `240`; crypto_major avg `0.0542` n `8`; equity avg `0.0125` n `196`; fx avg `0.0191` n `6`; index avg `-0.012` n `27`; metal avg `0.0451` n `21`; unknown avg `0.179` n `1338`
- 4h: commodity avg `-0.1412` n `13`; crypto_alt avg `0.43` n `240`; crypto_major avg `0.9848` n `8`; equity avg `0.1263` n `196`; fx avg `0.0273` n `6`; index avg `-0.0016` n `27`; metal avg `0.2115` n `21`; unknown avg `1.2511` n `1285`
- 24h: commodity avg `-0.6561` n `13`; crypto_alt avg `1.7255` n `240`; crypto_major avg `1.7023` n `8`; equity avg `2.0169` n `196`; fx avg `-0.0126` n `6`; index avg `0.1531` n `27`; metal avg `0.8494` n `21`; unknown avg `4.6404` n `1078`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1327`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1227`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1059`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
