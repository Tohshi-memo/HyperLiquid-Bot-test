# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T23:22:23.499029+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0032` n `13`; crypto_alt avg `-0.026` n `240`; crypto_major avg `-0.1656` n `8`; equity avg `0.0784` n `169`; fx avg `-0.0015` n `6`; index avg `0.0161` n `27`; metal avg `0.0982` n `21`; unknown avg `0.0894` n `1267`
- 1h: commodity avg `-0.191` n `13`; crypto_alt avg `-0.1429` n `240`; crypto_major avg `-0.462` n `8`; equity avg `-0.019` n `169`; fx avg `-0.0178` n `6`; index avg `0.0095` n `27`; metal avg `0.1084` n `21`; unknown avg `132.0313` n `1237`
- 4h: commodity avg `-0.1584` n `13`; crypto_alt avg `0.0462` n `240`; crypto_major avg `-0.2138` n `8`; equity avg `-0.4669` n `169`; fx avg `-0.0764` n `6`; index avg `-0.0415` n `27`; metal avg `0.0985` n `21`; unknown avg `19.8201` n `1179`
- 24h: commodity avg `-0.0801` n `13`; crypto_alt avg `4.8302` n `240`; crypto_major avg `6.9598` n `8`; equity avg `1.7559` n `169`; fx avg `-0.059` n `6`; index avg `0.1846` n `27`; metal avg `0.2921` n `21`; unknown avg `82.8278` n `1035`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1745`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1477`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1376`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1264`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.09`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0894`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
