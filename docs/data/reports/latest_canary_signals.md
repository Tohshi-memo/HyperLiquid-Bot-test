# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T14:52:31.671919+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.74` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `3.4479` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `3.2555` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `1.5256` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0052` n `13`; crypto_alt avg `1.1462` n `240`; crypto_major avg `1.6711` n `8`; equity avg `0.0542` n `169`; fx avg `-0.0158` n `6`; index avg `0.0048` n `27`; metal avg `0.0813` n `21`; unknown avg `3.6224` n `1272`
- 1h: commodity avg `0.2255` n `13`; crypto_alt avg `1.3338` n `240`; crypto_major avg `1.6464` n `8`; equity avg `1.2885` n `169`; fx avg `-0.0083` n `6`; index avg `0.1046` n `27`; metal avg `0.1208` n `21`; unknown avg `2.0124` n `1258`
- 4h: commodity avg `0.4079` n `13`; crypto_alt avg `2.2503` n `240`; crypto_major avg `3.6634` n `8`; equity avg `2.5155` n `169`; fx avg `0.0305` n `6`; index avg `0.2063` n `27`; metal avg `0.2155` n `21`; unknown avg `75.0633` n `1246`
- 24h: commodity avg `0.0066` n `13`; crypto_alt avg `1.4073` n `240`; crypto_major avg `5.6606` n `8`; equity avg `1.2631` n `169`; fx avg `0.171` n `6`; index avg `0.0871` n `27`; metal avg `0.203` n `21`; unknown avg `3.8899` n `1080`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1461`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1378`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0994`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0966`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
