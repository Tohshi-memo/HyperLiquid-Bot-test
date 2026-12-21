# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T08:37:33.391776+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0147` n `13`; crypto_alt avg `0.0259` n `240`; crypto_major avg `-0.0709` n `8`; equity avg `-0.0521` n `170`; fx avg `0.0045` n `6`; index avg `0.0012` n `27`; metal avg `-0.0051` n `21`; unknown avg `0.0552` n `1267`
- 1h: commodity avg `0.0019` n `13`; crypto_alt avg `-0.4206` n `240`; crypto_major avg `-0.9197` n `8`; equity avg `-0.1497` n `170`; fx avg `-0.0326` n `6`; index avg `-0.0177` n `27`; metal avg `-0.167` n `21`; unknown avg `0.0542` n `1073`
- 4h: commodity avg `-0.2516` n `13`; crypto_alt avg `-0.7739` n `240`; crypto_major avg `-0.5253` n `8`; equity avg `0.3165` n `170`; fx avg `-0.0343` n `6`; index avg `0.0269` n `27`; metal avg `-0.2368` n `21`; unknown avg `0.1134` n `1055`
- 24h: commodity avg `-0.1546` n `13`; crypto_alt avg `-2.7628` n `240`; crypto_major avg `-2.0305` n `8`; equity avg `1.0151` n `170`; fx avg `-0.1585` n `6`; index avg `0.0693` n `27`; metal avg `-0.0874` n `21`; unknown avg `0.7308` n `911`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0683`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.064`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.06`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0535`, n `668`, weak_sample_signal
