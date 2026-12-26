# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T01:07:31.131636+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0036` n `13`; crypto_alt avg `-0.179` n `240`; crypto_major avg `-0.3174` n `8`; equity avg `-0.0186` n `198`; fx avg `0.0012` n `6`; index avg `-0.0005` n `27`; metal avg `-0.0071` n `21`; unknown avg `7.4914` n `1356`
- 1h: commodity avg `-0.009` n `13`; crypto_alt avg `0.1816` n `240`; crypto_major avg `-0.1217` n `8`; equity avg `-0.0385` n `198`; fx avg `-0.0001` n `6`; index avg `0.0006` n `27`; metal avg `-0.0153` n `21`; unknown avg `0.8738` n `1344`
- 4h: commodity avg `-0.0491` n `13`; crypto_alt avg `0.865` n `240`; crypto_major avg `0.4907` n `8`; equity avg `0.058` n `198`; fx avg `0.0379` n `6`; index avg `0.0091` n `27`; metal avg `-0.0462` n `21`; unknown avg `180.371` n `1286`
- 24h: commodity avg `0.0679` n `13`; crypto_alt avg `0.5223` n `240`; crypto_major avg `0.3874` n `8`; equity avg `-0.3938` n `198`; fx avg `0.0073` n `6`; index avg `-0.041` n `27`; metal avg `0.0329` n `21`; unknown avg `160.5546` n `1078`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0755`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0702`, n `668`, weak_sample_signal
