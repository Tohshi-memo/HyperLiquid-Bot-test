# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T15:37:51.542968+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.91` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `3.4369` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `3.3923` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_metal_divergence: score `1.617` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.1917` n `13`; crypto_alt avg `-0.0543` n `240`; crypto_major avg `0.0679` n `8`; equity avg `-0.0776` n `169`; fx avg `-0.0183` n `6`; index avg `-0.0145` n `27`; metal avg `-0.0969` n `21`; unknown avg `0.5804` n `1272`
- 1h: commodity avg `-0.2565` n `13`; crypto_alt avg `0.9772` n `240`; crypto_major avg `1.7033` n `8`; equity avg `0.6822` n `169`; fx avg `-0.0252` n `6`; index avg `0.0142` n `27`; metal avg `0.0863` n `21`; unknown avg `1.0539` n `1262`
- 4h: commodity avg `0.1953` n `13`; crypto_alt avg `2.1928` n `240`; crypto_major avg `3.6322` n `8`; equity avg `3.0373` n `169`; fx avg `0.033` n `6`; index avg `0.2057` n `27`; metal avg `0.2399` n `21`; unknown avg `1.4568` n `1244`
- 24h: commodity avg `-0.1298` n `13`; crypto_alt avg `1.7791` n `240`; crypto_major avg `6.4201` n `8`; equity avg `3.0263` n `169`; fx avg `0.1551` n `6`; index avg `0.2052` n `27`; metal avg `0.3988` n `21`; unknown avg `26.7153` n `1076`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1706`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1621`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
