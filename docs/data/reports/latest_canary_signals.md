# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T15:52:39.331362+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.9` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `3.3909` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `3.1878` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.068` n `13`; crypto_alt avg `-0.1614` n `240`; crypto_major avg `-0.2484` n `8`; equity avg `0.0975` n `169`; fx avg `-0.0055` n `6`; index avg `0.0172` n `27`; metal avg `-0.0008` n `21`; unknown avg `0.1105` n `1276`
- 1h: commodity avg `-0.3188` n `13`; crypto_alt avg `-0.3241` n `240`; crypto_major avg `-0.218` n `8`; equity avg `0.7296` n `169`; fx avg `-0.0149` n `6`; index avg `0.0267` n `27`; metal avg `0.0043` n `21`; unknown avg `1.0153` n `1262`
- 4h: commodity avg `0.0241` n `13`; crypto_alt avg `2.0698` n `240`; crypto_major avg `3.415` n `8`; equity avg `3.3322` n `169`; fx avg `0.0138` n `6`; index avg `0.2324` n `27`; metal avg `0.2272` n `21`; unknown avg `1.9463` n `1246`
- 24h: commodity avg `-0.205` n `13`; crypto_alt avg `1.3444` n `240`; crypto_major avg `5.9729` n `8`; equity avg `2.9754` n `169`; fx avg `0.119` n `6`; index avg `0.2133` n `27`; metal avg `0.3802` n `21`; unknown avg `26.9013` n `1082`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1671`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1535`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1103`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1032`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
