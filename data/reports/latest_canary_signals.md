# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T12:22:29.914563+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0244` n `13`; crypto_alt avg `0.1385` n `240`; crypto_major avg `-0.0386` n `8`; equity avg `0.0835` n `169`; fx avg `-0.0143` n `6`; index avg `0.0117` n `27`; metal avg `0.0054` n `21`; unknown avg `-0.0119` n `1285`
- 1h: commodity avg `0.0163` n `13`; crypto_alt avg `-0.2733` n `240`; crypto_major avg `-0.2182` n `8`; equity avg `0.236` n `169`; fx avg `-0.0684` n `6`; index avg `0.0144` n `27`; metal avg `0.0514` n `21`; unknown avg `-0.0043` n `1254`
- 4h: commodity avg `0.1186` n `13`; crypto_alt avg `-0.6547` n `240`; crypto_major avg `-0.922` n `8`; equity avg `0.1706` n `169`; fx avg `-0.0938` n `6`; index avg `0.0177` n `27`; metal avg `-0.1031` n `21`; unknown avg `-0.3201` n `1228`
- 24h: commodity avg `0.1725` n `13`; crypto_alt avg `-0.4145` n `240`; crypto_major avg `-1.0761` n `8`; equity avg `0.6294` n `169`; fx avg `-0.0082` n `6`; index avg `-0.0506` n `27`; metal avg `-0.3028` n `21`; unknown avg `43.6406` n `1148`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1755`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1626`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1487`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1486`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0902`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0649`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0586`, n `668`, weak_sample_signal
