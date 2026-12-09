# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T15:22:26.097056+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.91` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `3.4072` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `3.3934` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `1.7012` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0704` n `13`; crypto_alt avg `-0.0524` n `240`; crypto_major avg `0.0108` n `8`; equity avg `0.0505` n `169`; fx avg `0.0028` n `6`; index avg `-0.0159` n `27`; metal avg `0.0754` n `21`; unknown avg `0.4043` n `1272`
- 1h: commodity avg `0.0904` n `13`; crypto_alt avg `1.3339` n `240`; crypto_major avg `1.9115` n `8`; equity avg `2.142` n `169`; fx avg `-0.0008` n `6`; index avg `0.1335` n `27`; metal avg `0.2103` n `21`; unknown avg `0.9047` n `1252`
- 4h: commodity avg `0.3388` n `13`; crypto_alt avg `2.2333` n `240`; crypto_major avg `3.7322` n `8`; equity avg `3.0967` n `169`; fx avg `0.0596` n `6`; index avg `0.2188` n `27`; metal avg `0.325` n `21`; unknown avg `1.6127` n `1242`
- 24h: commodity avg `0.017` n `13`; crypto_alt avg `1.7532` n `240`; crypto_major avg `6.1709` n `8`; equity avg `2.995` n `169`; fx avg `0.1785` n `6`; index avg `0.1925` n `27`; metal avg `0.4122` n `21`; unknown avg `44.8648` n `1080`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1744`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1625`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1514`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0985`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
