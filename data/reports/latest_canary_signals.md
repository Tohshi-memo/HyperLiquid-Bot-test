# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T02:22:27.051416+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.018` n `13`; crypto_alt avg `-0.1574` n `240`; crypto_major avg `-0.3459` n `8`; equity avg `0.0071` n `169`; fx avg `0.0` n `6`; index avg `0.0005` n `27`; metal avg `-0.0067` n `21`; unknown avg `0.4212` n `1275`
- 1h: commodity avg `-0.0209` n `13`; crypto_alt avg `-0.1843` n `240`; crypto_major avg `-0.1408` n `8`; equity avg `0.0596` n `169`; fx avg `-0.0116` n `6`; index avg `0.0081` n `27`; metal avg `-0.0072` n `21`; unknown avg `1.2069` n `1261`
- 4h: commodity avg `-0.035` n `13`; crypto_alt avg `0.1194` n `240`; crypto_major avg `0.5946` n `8`; equity avg `0.1741` n `169`; fx avg `-0.0245` n `6`; index avg `0.0073` n `27`; metal avg `-0.0099` n `21`; unknown avg `0.8889` n `1243`
- 24h: commodity avg `-1.1691` n `13`; crypto_alt avg `0.5256` n `240`; crypto_major avg `-0.0525` n `8`; equity avg `2.314` n `169`; fx avg `-0.1385` n `6`; index avg `0.253` n `27`; metal avg `0.6272` n `21`; unknown avg `7.162` n `954`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1736`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1157`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1137`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1096`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
