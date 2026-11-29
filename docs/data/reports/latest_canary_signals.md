# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T15:37:30.129265+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.2982` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.1302` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0069` n `13`; crypto_alt avg `-0.0255` n `239`; crypto_major avg `-0.0235` n `8`; equity avg `0.0799` n `168`; fx avg `0.0006` n `6`; index avg `0.0166` n `27`; metal avg `-0.0048` n `20`; unknown avg `-0.3377` n `1267`
- 1h: commodity avg `-0.003` n `13`; crypto_alt avg `0.3125` n `239`; crypto_major avg `0.253` n `8`; equity avg `0.0854` n `168`; fx avg `0.004` n `6`; index avg `-0.0076` n `27`; metal avg `0.0108` n `20`; unknown avg `27.6061` n `1255`
- 4h: commodity avg `-0.0645` n `13`; crypto_alt avg `2.2025` n `239`; crypto_major avg `2.2337` n `8`; equity avg `1.2231` n `168`; fx avg `0.021` n `6`; index avg `0.1229` n `27`; metal avg `0.1035` n `20`; unknown avg `0.3757` n `1238`
- 24h: commodity avg `0.0524` n `13`; crypto_alt avg `0.189` n `239`; crypto_major avg `1.5185` n `8`; equity avg `1.7366` n `168`; fx avg `0.0182` n `6`; index avg `0.1874` n `27`; metal avg `0.0751` n `20`; unknown avg `48.6075` n `1067`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.157`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1348`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1292`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1189`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0625`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0616`, n `668`, weak_sample_signal
