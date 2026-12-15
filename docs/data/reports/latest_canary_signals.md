# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T02:52:24.067130+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0118` n `13`; crypto_alt avg `0.0621` n `240`; crypto_major avg `0.0056` n `8`; equity avg `0.0598` n `169`; fx avg `0.0098` n `6`; index avg `-0.0003` n `27`; metal avg `0.1211` n `21`; unknown avg `4.0634` n `1279`
- 1h: commodity avg `-0.0649` n `13`; crypto_alt avg `-0.0011` n `240`; crypto_major avg `-0.0519` n `8`; equity avg `0.2679` n `169`; fx avg `0.0017` n `6`; index avg `0.0151` n `27`; metal avg `0.1942` n `21`; unknown avg `2.4372` n `1263`
- 4h: commodity avg `-0.0432` n `13`; crypto_alt avg `-0.1435` n `240`; crypto_major avg `0.5407` n `8`; equity avg `0.1623` n `169`; fx avg `0.1015` n `6`; index avg `-0.0686` n `27`; metal avg `0.2669` n `21`; unknown avg `2.8498` n `1245`
- 24h: commodity avg `-0.4233` n `13`; crypto_alt avg `-4.4867` n `240`; crypto_major avg `-3.8239` n `8`; equity avg `-1.9679` n `169`; fx avg `0.0494` n `6`; index avg `-0.2667` n `27`; metal avg `-0.462` n `21`; unknown avg `253.846` n `985`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1676`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1445`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1249`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1214`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.099`, n `668`, weak_sample_signal
