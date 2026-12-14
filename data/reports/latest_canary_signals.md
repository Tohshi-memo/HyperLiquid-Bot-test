# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T04:07:26.360267+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0081` n `13`; crypto_alt avg `0.0258` n `240`; crypto_major avg `-0.05` n `8`; equity avg `0.034` n `169`; fx avg `0.0085` n `6`; index avg `0.0055` n `27`; metal avg `0.0012` n `21`; unknown avg `0.141` n `1249`
- 1h: commodity avg `0.0921` n `13`; crypto_alt avg `-0.0797` n `240`; crypto_major avg `-0.179` n `8`; equity avg `0.0674` n `169`; fx avg `0.0204` n `6`; index avg `0.0304` n `27`; metal avg `-0.0551` n `21`; unknown avg `-0.1112` n `1247`
- 4h: commodity avg `0.1482` n `13`; crypto_alt avg `0.7632` n `240`; crypto_major avg `-0.0992` n `8`; equity avg `-0.3322` n `169`; fx avg `-0.0758` n `6`; index avg `0.012` n `27`; metal avg `-0.3711` n `21`; unknown avg `2.9333` n `1243`
- 24h: commodity avg `0.2385` n `13`; crypto_alt avg `0.4561` n `240`; crypto_major avg `-0.1001` n `8`; equity avg `-0.374` n `169`; fx avg `-0.0448` n `6`; index avg `0.0368` n `27`; metal avg `-0.2796` n `21`; unknown avg `0.389` n `1036`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1582`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1415`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1254`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0933`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
