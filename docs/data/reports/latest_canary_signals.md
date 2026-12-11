# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T18:37:30.750233+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0794` n `13`; crypto_alt avg `0.1507` n `240`; crypto_major avg `0.191` n `8`; equity avg `0.2106` n `169`; fx avg `0.0048` n `6`; index avg `0.0168` n `27`; metal avg `0.0632` n `21`; unknown avg `0.1651` n `1279`
- 1h: commodity avg `0.0167` n `13`; crypto_alt avg `0.2662` n `240`; crypto_major avg `0.2852` n `8`; equity avg `0.3415` n `169`; fx avg `0.0157` n `6`; index avg `0.0352` n `27`; metal avg `0.1568` n `21`; unknown avg `0.2091` n `1259`
- 4h: commodity avg `-0.0141` n `13`; crypto_alt avg `1.2797` n `240`; crypto_major avg `1.1776` n `8`; equity avg `1.5266` n `169`; fx avg `-0.0542` n `6`; index avg `0.2065` n `27`; metal avg `0.1858` n `21`; unknown avg `2.518` n `1245`
- 24h: commodity avg `-1.2578` n `13`; crypto_alt avg `-0.1845` n `240`; crypto_major avg `-1.8414` n `8`; equity avg `0.6724` n `169`; fx avg `-0.119` n `6`; index avg `0.0971` n `27`; metal avg `-0.031` n `21`; unknown avg `6.7255` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1191`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1157`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1087`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0819`, n `668`, weak_sample_signal
