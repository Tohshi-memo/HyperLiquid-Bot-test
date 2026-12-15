# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T02:41:47.493740+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0551` n `13`; crypto_alt avg `0.2303` n `240`; crypto_major avg `0.144` n `8`; equity avg `0.2173` n `169`; fx avg `0.0106` n `6`; index avg `0.0111` n `27`; metal avg `0.0989` n `21`; unknown avg `0.7556` n `1279`
- 1h: commodity avg `-0.0136` n `13`; crypto_alt avg `-0.0601` n `240`; crypto_major avg `0.0635` n `8`; equity avg `0.3427` n `169`; fx avg `-0.0025` n `6`; index avg `0.0074` n `27`; metal avg `0.1017` n `21`; unknown avg `0.217` n `1265`
- 4h: commodity avg `-0.069` n `13`; crypto_alt avg `-0.7072` n `240`; crypto_major avg `-0.3271` n `8`; equity avg `-0.1199` n `169`; fx avg `0.0883` n `6`; index avg `-0.0773` n `27`; metal avg `0.1232` n `21`; unknown avg `0.753` n `1247`
- 24h: commodity avg `-0.4764` n `13`; crypto_alt avg `-4.5901` n `240`; crypto_major avg `-3.9307` n `8`; equity avg `-2.0708` n `169`; fx avg `0.0295` n `6`; index avg `-0.2708` n `27`; metal avg `-0.6524` n `21`; unknown avg `253.0611` n `987`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1697`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1452`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1268`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1217`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1209`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1087`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0987`, n `668`, weak_sample_signal
