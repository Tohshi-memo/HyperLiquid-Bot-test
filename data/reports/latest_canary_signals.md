# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T02:37:25.359740+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0201` n `13`; crypto_alt avg `0.3101` n `240`; crypto_major avg `0.2457` n `8`; equity avg `0.3486` n `169`; fx avg `0.0093` n `6`; index avg `0.0498` n `27`; metal avg `0.1329` n `21`; unknown avg `0.1747` n `1280`
- 1h: commodity avg `-0.0213` n `13`; crypto_alt avg `0.8454` n `240`; crypto_major avg `0.3914` n `8`; equity avg `0.8496` n `169`; fx avg `0.0318` n `6`; index avg `0.1486` n `27`; metal avg `0.0605` n `21`; unknown avg `0.7738` n `1260`
- 4h: commodity avg `0.167` n `13`; crypto_alt avg `0.6253` n `240`; crypto_major avg `-0.4754` n `8`; equity avg `-0.1087` n `169`; fx avg `0.1477` n `6`; index avg `0.0446` n `27`; metal avg `-0.1641` n `21`; unknown avg `4.147` n `1238`
- 24h: commodity avg `0.0296` n `13`; crypto_alt avg `1.1781` n `240`; crypto_major avg `-0.3101` n `8`; equity avg `-0.8169` n `169`; fx avg `0.2964` n `6`; index avg `-0.1229` n `27`; metal avg `0.1031` n `21`; unknown avg `45.1123` n `1125`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1648`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1647`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1614`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1598`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1422`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1281`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1261`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1202`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
