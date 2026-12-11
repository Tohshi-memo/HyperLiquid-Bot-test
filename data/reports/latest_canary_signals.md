# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T02:22:28.088567+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0104` n `13`; crypto_alt avg `-0.0679` n `240`; crypto_major avg `0.1743` n `8`; equity avg `0.1243` n `169`; fx avg `0.0099` n `6`; index avg `0.0212` n `27`; metal avg `0.0541` n `21`; unknown avg `1.2139` n `1270`
- 1h: commodity avg `-0.0431` n `13`; crypto_alt avg `-0.4343` n `240`; crypto_major avg `-0.427` n `8`; equity avg `-0.4701` n `169`; fx avg `0.028` n `6`; index avg `-0.0559` n `27`; metal avg `-0.0981` n `21`; unknown avg `1.8954` n `1258`
- 4h: commodity avg `-0.2471` n `13`; crypto_alt avg `-0.571` n `240`; crypto_major avg `-0.6998` n `8`; equity avg `-1.2183` n `169`; fx avg `0.0714` n `6`; index avg `-0.1509` n `27`; metal avg `-0.3353` n `21`; unknown avg `1.9174` n `1206`
- 24h: commodity avg `-0.0393` n `13`; crypto_alt avg `-1.5091` n `240`; crypto_major avg `-2.6746` n `8`; equity avg `-3.9444` n `169`; fx avg `-0.0907` n `6`; index avg `-0.495` n `27`; metal avg `-0.997` n `21`; unknown avg `577.3079` n `1010`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1875`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1446`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
