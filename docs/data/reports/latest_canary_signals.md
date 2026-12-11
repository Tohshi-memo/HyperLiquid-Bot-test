# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T20:22:28.151114+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0196` n `13`; crypto_alt avg `-0.0946` n `240`; crypto_major avg `-0.1251` n `8`; equity avg `-0.0308` n `169`; fx avg `0.0031` n `6`; index avg `-0.0009` n `27`; metal avg `0.0018` n `21`; unknown avg `-0.0316` n `1273`
- 1h: commodity avg `-0.0662` n `13`; crypto_alt avg `-0.2935` n `240`; crypto_major avg `-0.1403` n `8`; equity avg `-0.1854` n `169`; fx avg `0.0045` n `6`; index avg `-0.033` n `27`; metal avg `0.0048` n `21`; unknown avg `4.3079` n `1249`
- 4h: commodity avg `-0.0957` n `13`; crypto_alt avg `-0.2466` n `240`; crypto_major avg `-0.4259` n `8`; equity avg `-0.7422` n `169`; fx avg `-0.0001` n `6`; index avg `-0.0635` n `27`; metal avg `0.055` n `21`; unknown avg `162.0069` n `1247`
- 24h: commodity avg `-1.4832` n `13`; crypto_alt avg `-0.936` n `240`; crypto_major avg `-2.4731` n `8`; equity avg `-0.2625` n `169`; fx avg `-0.0477` n `6`; index avg `0.0175` n `27`; metal avg `0.0392` n `21`; unknown avg `5.378` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1234`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1069`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal
