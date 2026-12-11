# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T23:07:36.117209+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0222` n `13`; crypto_alt avg `-0.1785` n `240`; crypto_major avg `-0.113` n `8`; equity avg `0.0414` n `169`; fx avg `-0.03` n `6`; index avg `0.0068` n `27`; metal avg `0.0042` n `21`; unknown avg `-0.0967` n `1255`
- 1h: commodity avg `0.049` n `13`; crypto_alt avg `0.2107` n `240`; crypto_major avg `0.2682` n `8`; equity avg `0.081` n `169`; fx avg `-0.031` n `6`; index avg `0.01` n `27`; metal avg `-0.0213` n `21`; unknown avg `-0.0629` n `1255`
- 4h: commodity avg `-0.2279` n `13`; crypto_alt avg `0.0083` n `240`; crypto_major avg `0.361` n `8`; equity avg `0.0317` n `169`; fx avg `-0.0474` n `6`; index avg `-0.0118` n `27`; metal avg `0.0144` n `21`; unknown avg `-0.1703` n `1165`
- 24h: commodity avg `-1.334` n `13`; crypto_alt avg `0.7698` n `240`; crypto_major avg `-0.3374` n `8`; equity avg `1.1759` n `169`; fx avg `-0.0729` n `6`; index avg `0.1132` n `27`; metal avg `0.248` n `21`; unknown avg `4.5571` n `954`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1174`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1114`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1103`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1033`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0933`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
