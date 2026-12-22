# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T11:07:50.359837+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `2.2898` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `2.1754` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.0061` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `-0.0587` n `13`; crypto_alt avg `0.1282` n `240`; crypto_major avg `0.1071` n `8`; equity avg `0.0784` n `188`; fx avg `-0.0026` n `6`; index avg `0.0057` n `27`; metal avg `0.0333` n `21`; unknown avg `0.2511` n `1256`
- 1h: commodity avg `-0.0705` n `13`; crypto_alt avg `0.1593` n `240`; crypto_major avg `0.6432` n `8`; equity avg `0.0665` n `188`; fx avg `-0.0281` n `6`; index avg `-0.0019` n `27`; metal avg `-0.0188` n `21`; unknown avg `-0.3324` n `1254`
- 4h: commodity avg `0.1593` n `13`; crypto_alt avg `1.5701` n `240`; crypto_major avg `2.1654` n `8`; equity avg `-0.1244` n `188`; fx avg `0.0397` n `6`; index avg `-0.0393` n `27`; metal avg `-0.01` n `21`; unknown avg `0.7829` n `1202`
- 24h: commodity avg `0.6302` n `13`; crypto_alt avg `-0.8346` n `240`; crypto_major avg `0.1513` n `8`; equity avg `-2.825` n `187`; fx avg `0.0713` n `6`; index avg `-0.3079` n `27`; metal avg `-0.5382` n `21`; unknown avg `0.432` n `982`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1206`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1154`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0707`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.064`, n `668`, weak_sample_signal
