# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T16:22:45.053408+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0976` n `13`; crypto_alt avg `0.1379` n `240`; crypto_major avg `0.3304` n `8`; equity avg `0.0761` n `169`; fx avg `0.0168` n `6`; index avg `0.009` n `27`; metal avg `0.026` n `21`; unknown avg `0.4022` n `1280`
- 1h: commodity avg `-0.2376` n `13`; crypto_alt avg `0.2725` n `240`; crypto_major avg `0.2393` n `8`; equity avg `0.6037` n `169`; fx avg `0.0184` n `6`; index avg `0.0248` n `27`; metal avg `0.0675` n `21`; unknown avg `66.1495` n `1252`
- 4h: commodity avg `-0.2153` n `13`; crypto_alt avg `-0.3178` n `240`; crypto_major avg `-0.2493` n `8`; equity avg `0.4683` n `169`; fx avg `0.0276` n `6`; index avg `-0.0034` n `27`; metal avg `0.1` n `21`; unknown avg `66.9216` n `1250`
- 24h: commodity avg `-0.4675` n `13`; crypto_alt avg `-3.249` n `240`; crypto_major avg `-3.3144` n `8`; equity avg `-1.5234` n `169`; fx avg `0.1922` n `6`; index avg `-0.2734` n `27`; metal avg `0.2152` n `21`; unknown avg `75.9616` n `1113`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1586`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1496`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1426`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1261`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1215`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1087`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1086`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1071`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
