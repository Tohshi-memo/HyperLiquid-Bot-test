# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T22:52:35.971891+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `6.2323` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `5.9296` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `5.2412` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.58` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.2025` n `13`; crypto_alt avg `0.2445` n `240`; crypto_major avg `0.5821` n `8`; equity avg `0.0968` n `188`; fx avg `0.0018` n `6`; index avg `0.0014` n `27`; metal avg `0.0108` n `21`; unknown avg `0.3292` n `1372`
- 1h: commodity avg `-0.1715` n `13`; crypto_alt avg `0.7306` n `240`; crypto_major avg `0.766` n `8`; equity avg `0.1008` n `188`; fx avg `-0.0125` n `6`; index avg `0.0002` n `27`; metal avg `0.0483` n `21`; unknown avg `0.6356` n `1344`
- 4h: commodity avg `-0.1239` n `13`; crypto_alt avg `4.7229` n `240`; crypto_major avg `6.1084` n `8`; equity avg `0.8672` n `188`; fx avg `-0.0138` n `6`; index avg `0.0503` n `27`; metal avg `0.1788` n `21`; unknown avg `10.6616` n `1186`
- 24h: commodity avg `0.5124` n `13`; crypto_alt avg `3.171` n `240`; crypto_major avg `5.3763` n `8`; equity avg `-1.7652` n `188`; fx avg `0.0638` n `6`; index avg `-0.161` n `27`; metal avg `-0.1586` n `21`; unknown avg `6.9903` n `1014`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1349`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1281`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1258`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
