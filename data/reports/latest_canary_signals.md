# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T17:37:34.456168+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0028` n `13`; crypto_alt avg `0.0339` n `240`; crypto_major avg `0.0678` n `8`; equity avg `-0.0587` n `169`; fx avg `-0.0071` n `6`; index avg `-0.0064` n `27`; metal avg `0.0137` n `21`; unknown avg `-0.1719` n `1279`
- 1h: commodity avg `0.0753` n `13`; crypto_alt avg `-0.3912` n `240`; crypto_major avg `-0.2072` n `8`; equity avg `-1.1588` n `169`; fx avg `-0.0308` n `6`; index avg `-0.1467` n `27`; metal avg `-0.1076` n `21`; unknown avg `88.5967` n `1263`
- 4h: commodity avg `0.0143` n `13`; crypto_alt avg `-1.1074` n `240`; crypto_major avg `-0.6503` n `8`; equity avg `-0.7153` n `169`; fx avg `-0.077` n `6`; index avg `-0.0993` n `27`; metal avg `-0.549` n `21`; unknown avg `-0.4723` n `1249`
- 24h: commodity avg `-0.046` n `13`; crypto_alt avg `-1.2521` n `240`; crypto_major avg `-1.1969` n `8`; equity avg `-1.6359` n `169`; fx avg `-0.1177` n `6`; index avg `-0.1495` n `27`; metal avg `-0.8831` n `21`; unknown avg `-0.7609` n `1019`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1744`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1212`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1175`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1137`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1097`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.098`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
