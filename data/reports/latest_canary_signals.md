# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T07:22:32.452603+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0012` n `13`; crypto_alt avg `0.1743` n `240`; crypto_major avg `0.0279` n `8`; equity avg `-0.0028` n `170`; fx avg `0.0008` n `6`; index avg `-0.0` n `27`; metal avg `0.0021` n `21`; unknown avg `-0.0511` n `1284`
- 1h: commodity avg `-0.0224` n `13`; crypto_alt avg `-0.1473` n `240`; crypto_major avg `-0.2983` n `8`; equity avg `-0.0704` n `170`; fx avg `0.0031` n `6`; index avg `-0.0024` n `27`; metal avg `-0.0133` n `21`; unknown avg `0.0676` n `1266`
- 4h: commodity avg `-0.0191` n `13`; crypto_alt avg `0.5908` n `240`; crypto_major avg `0.4436` n `8`; equity avg `0.0745` n `170`; fx avg `-0.0276` n `6`; index avg `0.0093` n `27`; metal avg `0.007` n `21`; unknown avg `-0.0599` n `1224`
- 24h: commodity avg `0.026` n `13`; crypto_alt avg `-0.6923` n `240`; crypto_major avg `-1.0324` n `8`; equity avg `-0.3958` n `170`; fx avg `-0.0253` n `6`; index avg `-0.0298` n `27`; metal avg `-0.035` n `21`; unknown avg `5.2457` n `920`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1201`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0651`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0632`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0622`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
