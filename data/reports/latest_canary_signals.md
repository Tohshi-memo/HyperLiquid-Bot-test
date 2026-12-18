# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T16:52:48.617745+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.2597` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.1235` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `-0.0017` n `13`; crypto_alt avg `0.1486` n `240`; crypto_major avg `0.1353` n `8`; equity avg `0.2147` n `170`; fx avg `0.0028` n `6`; index avg `0.0143` n `27`; metal avg `0.0003` n `21`; unknown avg `0.0418` n `1279`
- 1h: commodity avg `-0.0879` n `13`; crypto_alt avg `0.9154` n `240`; crypto_major avg `1.166` n `8`; equity avg `0.4927` n `170`; fx avg `-0.0041` n `6`; index avg `0.0748` n `27`; metal avg `0.1247` n `21`; unknown avg `0.5555` n `1249`
- 4h: commodity avg `0.2189` n `13`; crypto_alt avg `1.5157` n `240`; crypto_major avg `2.3424` n `8`; equity avg `1.5829` n `170`; fx avg `-0.0758` n `6`; index avg `0.1766` n `27`; metal avg `0.0827` n `21`; unknown avg `30.6771` n `1247`
- 24h: commodity avg `-0.0446` n `13`; crypto_alt avg `0.3967` n `240`; crypto_major avg `-0.0548` n `8`; equity avg `0.7942` n `170`; fx avg `-0.052` n `6`; index avg `0.1373` n `27`; metal avg `-0.1292` n `21`; unknown avg `280.215` n `1110`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1238`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1194`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1093`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
