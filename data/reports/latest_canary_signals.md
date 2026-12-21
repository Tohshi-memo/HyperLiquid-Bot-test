# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T03:37:35.944748+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.025` n `13`; crypto_alt avg `-0.0402` n `240`; crypto_major avg `-0.2018` n `8`; equity avg `-0.0269` n `170`; fx avg `0.0106` n `6`; index avg `-0.016` n `27`; metal avg `0.0312` n `21`; unknown avg `1.9062` n `1279`
- 1h: commodity avg `-0.074` n `13`; crypto_alt avg `0.124` n `240`; crypto_major avg `-0.125` n `8`; equity avg `0.6142` n `170`; fx avg `-0.0081` n `6`; index avg `0.0506` n `27`; metal avg `-0.0102` n `21`; unknown avg `0.2679` n `1269`
- 4h: commodity avg `0.1079` n `13`; crypto_alt avg `-0.1982` n `240`; crypto_major avg `-0.7354` n `8`; equity avg `0.6653` n `170`; fx avg `-0.0518` n `6`; index avg `0.0266` n `27`; metal avg `-0.1367` n `21`; unknown avg `0.9784` n `1233`
- 24h: commodity avg `0.0461` n `13`; crypto_alt avg `-1.6704` n `240`; crypto_major avg `-0.8705` n `8`; equity avg `0.6441` n `170`; fx avg `-0.0963` n `6`; index avg `0.0542` n `27`; metal avg `0.0745` n `21`; unknown avg `1.3361` n `982`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0679`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
