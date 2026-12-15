# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T11:22:35.948093+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `1.9201` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `1.5486` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0701` n `13`; crypto_alt avg `-0.067` n `240`; crypto_major avg `-0.2166` n `8`; equity avg `-0.2141` n `169`; fx avg `-0.01` n `6`; index avg `-0.0389` n `27`; metal avg `-0.0656` n `21`; unknown avg `0.3535` n `1278`
- 1h: commodity avg `0.1001` n `13`; crypto_alt avg `-0.0865` n `240`; crypto_major avg `0.2056` n `8`; equity avg `-0.1557` n `169`; fx avg `-0.0313` n `6`; index avg `-0.0129` n `27`; metal avg `-0.0847` n `21`; unknown avg `70.0951` n `1264`
- 4h: commodity avg `-0.2252` n `13`; crypto_alt avg `0.7491` n `240`; crypto_major avg `1.4248` n `8`; equity avg `-0.4953` n `169`; fx avg `0.0173` n `6`; index avg `-0.0788` n `27`; metal avg `-0.1238` n `21`; unknown avg `74.9975` n `1188`
- 24h: commodity avg `-0.5216` n `13`; crypto_alt avg `-3.5411` n `240`; crypto_major avg `-3.1979` n `8`; equity avg `-1.5286` n `169`; fx avg `0.0638` n `6`; index avg `-0.2053` n `27`; metal avg `0.006` n `21`; unknown avg `79.351` n `1117`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1567`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1397`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1208`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1097`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1044`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
