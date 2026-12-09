# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T10:22:27.060065+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.64` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `2.1635` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `1.8873` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.7903` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0163` n `13`; crypto_alt avg `0.58` n `240`; crypto_major avg `0.8748` n `8`; equity avg `0.1897` n `169`; fx avg `0.0086` n `6`; index avg `0.007` n `27`; metal avg `-0.0482` n `21`; unknown avg `1.0823` n `1270`
- 1h: commodity avg `-0.0616` n `13`; crypto_alt avg `0.4027` n `240`; crypto_major avg `0.8548` n `8`; equity avg `0.0617` n `169`; fx avg `0.0159` n `6`; index avg `-0.0081` n `27`; metal avg `-0.0023` n `21`; unknown avg `22.6616` n `1254`
- 4h: commodity avg `-0.1704` n `13`; crypto_alt avg `0.7275` n `240`; crypto_major avg `1.9931` n `8`; equity avg `0.2028` n `169`; fx avg `0.0583` n `6`; index avg `0.0154` n `27`; metal avg `0.1058` n `21`; unknown avg `111.8527` n `1148`
- 24h: commodity avg `-0.3345` n `13`; crypto_alt avg `-1.2787` n `240`; crypto_major avg `1.3315` n `8`; equity avg `-1.691` n `169`; fx avg `0.1343` n `6`; index avg `-0.1124` n `27`; metal avg `-0.1206` n `21`; unknown avg `5.2038` n `1084`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1761`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1069`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1042`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
