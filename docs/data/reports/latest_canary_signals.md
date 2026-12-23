# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T21:22:28.628806+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0139` n `13`; crypto_alt avg `-0.1881` n `240`; crypto_major avg `-0.2862` n `8`; equity avg `0.0367` n `196`; fx avg `-0.0041` n `6`; index avg `0.0034` n `27`; metal avg `-0.0111` n `21`; unknown avg `0.0201` n `1368`
- 1h: commodity avg `-0.0521` n `13`; crypto_alt avg `-0.1565` n `240`; crypto_major avg `-0.3776` n `8`; equity avg `0.3684` n `196`; fx avg `-0.01` n `6`; index avg `0.047` n `27`; metal avg `0.0596` n `21`; unknown avg `1.7049` n `1188`
- 4h: commodity avg `-0.0344` n `13`; crypto_alt avg `0.5956` n `240`; crypto_major avg `0.4512` n `8`; equity avg `1.476` n `196`; fx avg `0.0048` n `6`; index avg `0.1354` n `27`; metal avg `0.1372` n `21`; unknown avg `3.0324` n `1176`
- 24h: commodity avg `-0.8042` n `13`; crypto_alt avg `-0.3498` n `240`; crypto_major avg `-1.7019` n `8`; equity avg `1.4705` n `194`; fx avg `-0.0712` n `6`; index avg `0.1834` n `27`; metal avg `0.3593` n `21`; unknown avg `5.6639` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1349`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0672`, n `668`, weak_sample_signal
