# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T21:22:36.219437+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0356` n `13`; crypto_alt avg `0.2715` n `240`; crypto_major avg `0.2001` n `8`; equity avg `0.1022` n `169`; fx avg `0.008` n `6`; index avg `0.0143` n `27`; metal avg `0.0354` n `21`; unknown avg `8.1207` n `1227`
- 1h: commodity avg `-0.0116` n `13`; crypto_alt avg `0.4791` n `240`; crypto_major avg `0.5247` n `8`; equity avg `0.3547` n `169`; fx avg `-0.0017` n `6`; index avg `0.0313` n `27`; metal avg `0.055` n `21`; unknown avg `0.5265` n `1197`
- 4h: commodity avg `-0.162` n `13`; crypto_alt avg `0.1238` n `240`; crypto_major avg `0.4298` n `8`; equity avg `-0.0441` n `169`; fx avg `0.0105` n `6`; index avg `-0.0213` n `27`; metal avg `0.1313` n `21`; unknown avg `4.4866` n `1185`
- 24h: commodity avg `-1.4356` n `13`; crypto_alt avg `0.0938` n `240`; crypto_major avg `-1.2652` n `8`; equity avg `0.9377` n `169`; fx avg `-0.0341` n `6`; index avg `0.1173` n `27`; metal avg `0.2053` n `21`; unknown avg `215.5821` n `952`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1234`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1174`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1058`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
