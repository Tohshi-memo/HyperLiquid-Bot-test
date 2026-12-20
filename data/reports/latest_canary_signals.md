# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T07:07:47.155183+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0137` n `13`; crypto_alt avg `-0.1255` n `240`; crypto_major avg `-0.1793` n `8`; equity avg `-0.0552` n `170`; fx avg `0.0008` n `6`; index avg `0.0017` n `27`; metal avg `-0.0032` n `21`; unknown avg `-0.0298` n `1272`
- 1h: commodity avg `-0.0219` n `13`; crypto_alt avg `-0.0874` n `240`; crypto_major avg `-0.0788` n `8`; equity avg `-0.0224` n `170`; fx avg `-0.0019` n `6`; index avg `-0.0008` n `27`; metal avg `-0.0069` n `21`; unknown avg `-0.0493` n `1270`
- 4h: commodity avg `-0.0266` n `13`; crypto_alt avg `0.2215` n `240`; crypto_major avg `0.2096` n `8`; equity avg `0.0114` n `170`; fx avg `-0.0307` n `6`; index avg `0.0059` n `27`; metal avg `0.003` n `21`; unknown avg `-0.0845` n `1232`
- 24h: commodity avg `0.022` n `13`; crypto_alt avg `-0.7964` n `240`; crypto_major avg `-0.9522` n `8`; equity avg `-0.3691` n `170`; fx avg `-0.0261` n `6`; index avg `-0.0229` n `27`; metal avg `-0.0404` n `21`; unknown avg `4.9911` n `924`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1201`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0646`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0629`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0621`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
