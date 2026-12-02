# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T17:37:26.060037+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0436` n `13`; crypto_alt avg `0.1085` n `240`; crypto_major avg `0.2018` n `8`; equity avg `0.4126` n `168`; fx avg `0.0094` n `6`; index avg `0.0401` n `27`; metal avg `0.0429` n `21`; unknown avg `3.4093` n `1267`
- 1h: commodity avg `-0.0767` n `13`; crypto_alt avg `0.2658` n `240`; crypto_major avg `0.083` n `8`; equity avg `0.7813` n `168`; fx avg `-0.0167` n `6`; index avg `0.0671` n `27`; metal avg `0.0656` n `21`; unknown avg `4.7881` n `1261`
- 4h: commodity avg `-0.1867` n `13`; crypto_alt avg `-0.2836` n `240`; crypto_major avg `-0.4041` n `8`; equity avg `1.0367` n `168`; fx avg `-0.0931` n `6`; index avg `0.0415` n `27`; metal avg `-0.0138` n `21`; unknown avg `4.9464` n `1239`
- 24h: commodity avg `-0.001` n `13`; crypto_alt avg `-0.8091` n `240`; crypto_major avg `-1.296` n `8`; equity avg `-0.1072` n `168`; fx avg `-0.0251` n `6`; index avg `0.0278` n `27`; metal avg `0.7036` n `21`; unknown avg `5.4816` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0541`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0538`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0535`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0468`, n `668`, weak_sample_signal
