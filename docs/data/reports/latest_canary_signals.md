# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T07:52:26.421402+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0084` n `13`; crypto_alt avg `0.0399` n `240`; crypto_major avg `-0.1336` n `8`; equity avg `-0.0355` n `169`; fx avg `-0.0015` n `6`; index avg `-0.0077` n `27`; metal avg `-0.0065` n `21`; unknown avg `0.0357` n `1273`
- 1h: commodity avg `0.0337` n `13`; crypto_alt avg `-0.0992` n `240`; crypto_major avg `-0.2159` n `8`; equity avg `-0.1003` n `169`; fx avg `-0.007` n `6`; index avg `-0.0032` n `27`; metal avg `-0.0105` n `21`; unknown avg `-0.0375` n `1261`
- 4h: commodity avg `-0.0248` n `13`; crypto_alt avg `-0.3946` n `240`; crypto_major avg `0.269` n `8`; equity avg `-0.0012` n `169`; fx avg `-0.0094` n `6`; index avg `0.0004` n `27`; metal avg `-0.0025` n `21`; unknown avg `-0.1962` n `1217`
- 24h: commodity avg `-0.8062` n `13`; crypto_alt avg `1.5807` n `240`; crypto_major avg `1.8035` n `8`; equity avg `2.1949` n `169`; fx avg `-0.0994` n `6`; index avg `0.3232` n `27`; metal avg `0.3285` n `21`; unknown avg `7.0581` n `1052`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1696`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1103`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.103`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.094`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
