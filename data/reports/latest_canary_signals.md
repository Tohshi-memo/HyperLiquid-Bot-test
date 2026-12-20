# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T13:52:50.527492+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0061` n `13`; crypto_alt avg `0.1742` n `240`; crypto_major avg `-0.0216` n `8`; equity avg `0.0255` n `170`; fx avg `-0.0005` n `6`; index avg `0.0025` n `27`; metal avg `0.0046` n `21`; unknown avg `0.4136` n `1285`
- 1h: commodity avg `0.0304` n `13`; crypto_alt avg `1.4459` n `240`; crypto_major avg `1.334` n `8`; equity avg `0.2869` n `170`; fx avg `0.0055` n `6`; index avg `0.012` n `27`; metal avg `0.0398` n `21`; unknown avg `1.3892` n `1273`
- 4h: commodity avg `0.0277` n `13`; crypto_alt avg `0.8847` n `240`; crypto_major avg `1.4184` n `8`; equity avg `0.131` n `170`; fx avg `0.0147` n `6`; index avg `0.0011` n `27`; metal avg `0.0423` n `21`; unknown avg `0.6719` n `1261`
- 24h: commodity avg `0.0582` n `13`; crypto_alt avg `0.1168` n `240`; crypto_major avg `0.7104` n `8`; equity avg `-0.2972` n `170`; fx avg `0.0021` n `6`; index avg `-0.0309` n `27`; metal avg `0.0072` n `21`; unknown avg `0.1913` n `988`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0563`, n `668`, weak_sample_signal
