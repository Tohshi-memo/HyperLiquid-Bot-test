# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T16:07:43.388845+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.94` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `3.3606` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `3.1948` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0369` n `13`; crypto_alt avg `0.0255` n `240`; crypto_major avg `-0.1565` n `8`; equity avg `-0.0566` n `169`; fx avg `-0.0079` n `6`; index avg `-0.0008` n `27`; metal avg `-0.044` n `21`; unknown avg `0.3476` n `1248`
- 1h: commodity avg `-0.2926` n `13`; crypto_alt avg `-0.2455` n `240`; crypto_major avg `-0.3263` n `8`; equity avg `0.0145` n `169`; fx avg `-0.029` n `6`; index avg `-0.014` n `27`; metal avg `-0.0666` n `21`; unknown avg `0.6457` n `1246`
- 4h: commodity avg `0.0524` n `13`; crypto_alt avg `2.3927` n `240`; crypto_major avg `3.413` n `8`; equity avg `3.4514` n `169`; fx avg `-0.0053` n `6`; index avg `0.2445` n `27`; metal avg `0.2182` n `21`; unknown avg `1.853` n `1244`
- 24h: commodity avg `-0.1456` n `13`; crypto_alt avg `1.5126` n `240`; crypto_major avg `6.1668` n `8`; equity avg `3.1892` n `169`; fx avg `0.1111` n `6`; index avg `0.248` n `27`; metal avg `0.3172` n `21`; unknown avg `25.8759` n `1076`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1634`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1391`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1058`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
