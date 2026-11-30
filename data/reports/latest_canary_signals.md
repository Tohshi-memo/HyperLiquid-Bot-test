# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T01:07:25.477588+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0476` n `13`; crypto_alt avg `0.0654` n `239`; crypto_major avg `-0.0701` n `8`; equity avg `0.2576` n `168`; fx avg `-0.0352` n `6`; index avg `0.0033` n `27`; metal avg `0.1034` n `21`; unknown avg `0.5002` n `1251`
- 1h: commodity avg `-0.1084` n `13`; crypto_alt avg `-0.0215` n `239`; crypto_major avg `-0.0456` n `8`; equity avg `0.644` n `168`; fx avg `-0.0126` n `6`; index avg `0.059` n `27`; metal avg `-0.0083` n `21`; unknown avg `3.0131` n `1251`
- 4h: commodity avg `-0.2333` n `13`; crypto_alt avg `-0.1904` n `239`; crypto_major avg `0.171` n `8`; equity avg `0.6985` n `168`; fx avg `-0.0012` n `6`; index avg `0.0754` n `27`; metal avg `0.1404` n `21`; unknown avg `177.7707` n `1161`
- 24h: commodity avg `-0.2729` n `13`; crypto_alt avg `0.5463` n `239`; crypto_major avg `1.5661` n `8`; equity avg `2.2347` n `168`; fx avg `0.0129` n `6`; index avg `0.2454` n `27`; metal avg `0.1946` n `20`; unknown avg `229.3779` n `988`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1523`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.149`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1257`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1238`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.068`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0546`, n `668`, weak_sample_signal
