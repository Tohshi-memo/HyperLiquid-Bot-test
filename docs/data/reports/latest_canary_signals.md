# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T00:22:42.954721+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.7659` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0113` n `13`; crypto_alt avg `-0.0119` n `240`; crypto_major avg `0.3414` n `8`; equity avg `0.0449` n `169`; fx avg `-0.0199` n `6`; index avg `0.0041` n `27`; metal avg `0.0228` n `21`; unknown avg `-0.0659` n `1257`
- 1h: commodity avg `0.0041` n `13`; crypto_alt avg `-0.1809` n `240`; crypto_major avg `0.0578` n `8`; equity avg `-0.0122` n `169`; fx avg `-0.0635` n `6`; index avg `-0.0332` n `27`; metal avg `0.0295` n `21`; unknown avg `-0.1822` n `1241`
- 4h: commodity avg `0.0147` n `13`; crypto_alt avg `1.1349` n `240`; crypto_major avg `1.6167` n `8`; equity avg `0.2749` n `169`; fx avg `-0.0445` n `6`; index avg `-0.006` n `27`; metal avg `-0.1492` n `21`; unknown avg `164.653` n `1223`
- 24h: commodity avg `-0.415` n `13`; crypto_alt avg `-2.0767` n `240`; crypto_major avg `-3.7293` n `8`; equity avg `3.2196` n `169`; fx avg `-0.1844` n `6`; index avg `0.2669` n `27`; metal avg `0.5177` n `21`; unknown avg `158.0024` n `1028`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0721`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0712`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0577`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0567`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0526`, n `668`, weak_sample_signal
