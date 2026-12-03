# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T14:52:34.212726+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `1.5245` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0092` n `13`; crypto_alt avg `-0.7741` n `240`; crypto_major avg `-0.8241` n `8`; equity avg `-0.064` n `168`; fx avg `0.0011` n `6`; index avg `0.0174` n `27`; metal avg `0.0003` n `21`; unknown avg `3.8612` n `1268`
- 1h: commodity avg `-0.0846` n `13`; crypto_alt avg `1.7492` n `240`; crypto_major avg `1.6299` n `8`; equity avg `1.091` n `168`; fx avg `0.0001` n `6`; index avg `0.0765` n `27`; metal avg `0.1054` n `21`; unknown avg `-0.4207` n `1254`
- 4h: commodity avg `-0.2005` n `13`; crypto_alt avg `2.796` n `240`; crypto_major avg `1.3991` n `8`; equity avg `0.7205` n `168`; fx avg `-0.0145` n `6`; index avg `0.0917` n `27`; metal avg `0.0368` n `21`; unknown avg `179.6824` n `1241`
- 24h: commodity avg `-0.6949` n `13`; crypto_alt avg `-3.5386` n `240`; crypto_major avg `-6.946` n `8`; equity avg `0.3897` n `168`; fx avg `-0.2243` n `6`; index avg `0.0305` n `27`; metal avg `0.4645` n `21`; unknown avg `264.5105` n `1003`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0606`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0583`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0528`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0507`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.05`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0466`, n `668`, weak_sample_signal
