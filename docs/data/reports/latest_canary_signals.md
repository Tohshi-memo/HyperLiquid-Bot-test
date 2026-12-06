# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T11:37:24.712753+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0` n `13`; crypto_alt avg `0.2317` n `240`; crypto_major avg `0.0426` n `8`; equity avg `-0.0507` n `169`; fx avg `0.0003` n `6`; index avg `0.0003` n `27`; metal avg `-0.0019` n `21`; unknown avg `157.373` n `1271`
- 1h: commodity avg `-0.0097` n `13`; crypto_alt avg `0.4682` n `240`; crypto_major avg `0.1217` n `8`; equity avg `0.1793` n `169`; fx avg `-0.0124` n `6`; index avg `0.0266` n `27`; metal avg `0.0131` n `21`; unknown avg `-0.0575` n `1255`
- 4h: commodity avg `0.0004` n `13`; crypto_alt avg `1.8249` n `240`; crypto_major avg `1.2897` n `8`; equity avg `0.413` n `169`; fx avg `-0.0329` n `6`; index avg `0.0362` n `27`; metal avg `0.0336` n `21`; unknown avg `224.6854` n `1157`
- 24h: commodity avg `0.0303` n `13`; crypto_alt avg `3.1295` n `240`; crypto_major avg `2.4931` n `8`; equity avg `0.5518` n `169`; fx avg `0.0409` n `6`; index avg `-0.0439` n `27`; metal avg `0.0281` n `21`; unknown avg `230.1036` n `1075`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1357`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
