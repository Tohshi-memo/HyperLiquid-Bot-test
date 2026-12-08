# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T22:11:28.528502+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.08` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0016` n `13`; crypto_alt avg `-0.2042` n `240`; crypto_major avg `-0.1143` n `8`; equity avg `0.026` n `169`; fx avg `0.0034` n `6`; index avg `0.0015` n `27`; metal avg `0.0067` n `21`; unknown avg `2.7596` n `1252`
- 1h: commodity avg `0.0143` n `13`; crypto_alt avg `-0.3248` n `240`; crypto_major avg `-0.1702` n `8`; equity avg `-0.0444` n `169`; fx avg `-0.0054` n `6`; index avg `-0.0041` n `27`; metal avg `0.0187` n `21`; unknown avg `1.4555` n `1242`
- 4h: commodity avg `0.0072` n `13`; crypto_alt avg `-0.7619` n `240`; crypto_major avg `-0.5368` n `8`; equity avg `0.0418` n `169`; fx avg `-0.0016` n `6`; index avg `0.0198` n `27`; metal avg `0.0143` n `21`; unknown avg `2.9326` n `1199`
- 24h: commodity avg `0.2903` n `13`; crypto_alt avg `0.1906` n `240`; crypto_major avg `-0.0964` n `8`; equity avg `0.5842` n `169`; fx avg `0.1277` n `6`; index avg `0.146` n `27`; metal avg `-0.2356` n `21`; unknown avg `3.5222` n `1130`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1424`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.135`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.09`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
