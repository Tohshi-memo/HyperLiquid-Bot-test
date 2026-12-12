# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T02:53:07.138453+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0251` n `13`; crypto_alt avg `-0.0267` n `240`; crypto_major avg `-0.0244` n `8`; equity avg `-0.0889` n `169`; fx avg `0.0` n `6`; index avg `-0.0077` n `27`; metal avg `-0.0044` n `21`; unknown avg `0.5363` n `1275`
- 1h: commodity avg `-0.0356` n `13`; crypto_alt avg `-0.0389` n `240`; crypto_major avg `-0.1413` n `8`; equity avg `0.0251` n `169`; fx avg `-0.0031` n `6`; index avg `0.0028` n `27`; metal avg `0.0104` n `21`; unknown avg `-0.0891` n `1261`
- 4h: commodity avg `-0.0371` n `13`; crypto_alt avg `-0.1778` n `240`; crypto_major avg `0.345` n `8`; equity avg `0.1059` n `169`; fx avg `-0.0194` n `6`; index avg `-0.0029` n `27`; metal avg `0.0116` n `21`; unknown avg `1.0169` n `1243`
- 24h: commodity avg `-1.1469` n `13`; crypto_alt avg `1.042` n `240`; crypto_major avg `0.4575` n `8`; equity avg `2.469` n `169`; fx avg `-0.1499` n `6`; index avg `0.2848` n `27`; metal avg `0.7325` n `21`; unknown avg `7.146` n `954`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.11`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1094`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
