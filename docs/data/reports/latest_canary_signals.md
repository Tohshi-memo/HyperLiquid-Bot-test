# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T16:22:33.174852+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0494` n `13`; crypto_alt avg `0.0079` n `240`; crypto_major avg `-0.0439` n `8`; equity avg `0.001` n `169`; fx avg `-0.0023` n `6`; index avg `0.0011` n `27`; metal avg `0.0167` n `21`; unknown avg `2.9755` n `1268`
- 1h: commodity avg `-0.05` n `13`; crypto_alt avg `0.2078` n `240`; crypto_major avg `-0.0553` n `8`; equity avg `-0.001` n `169`; fx avg `0.0017` n `6`; index avg `-0.0018` n `27`; metal avg `0.0175` n `21`; unknown avg `256.4298` n `1248`
- 4h: commodity avg `0.0253` n `13`; crypto_alt avg `0.4025` n `240`; crypto_major avg `0.3578` n `8`; equity avg `0.1847` n `169`; fx avg `0.0072` n `6`; index avg `0.0055` n `27`; metal avg `0.038` n `21`; unknown avg `163.7039` n `1247`
- 24h: commodity avg `-0.2323` n `13`; crypto_alt avg `0.2526` n `240`; crypto_major avg `1.9364` n `8`; equity avg `0.1113` n `169`; fx avg `-0.0219` n `6`; index avg `-0.0248` n `27`; metal avg `0.1835` n `21`; unknown avg `1.5876` n `1109`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1646`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1469`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1138`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.11`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
