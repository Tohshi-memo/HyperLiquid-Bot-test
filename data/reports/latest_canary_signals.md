# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T10:07:37.203111+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0057` n `13`; crypto_alt avg `0.1178` n `240`; crypto_major avg `0.1587` n `8`; equity avg `0.1541` n `169`; fx avg `0.0248` n `6`; index avg `0.0101` n `27`; metal avg `0.054` n `21`; unknown avg `0.9733` n `1259`
- 1h: commodity avg `0.0713` n `13`; crypto_alt avg `0.8879` n `240`; crypto_major avg `0.9894` n `8`; equity avg `1.2216` n `169`; fx avg `0.0133` n `6`; index avg `0.1006` n `27`; metal avg `0.2193` n `21`; unknown avg `21.9963` n `1260`
- 4h: commodity avg `-0.0825` n `13`; crypto_alt avg `0.3499` n `240`; crypto_major avg `0.4328` n `8`; equity avg `0.9235` n `169`; fx avg `0.0939` n `6`; index avg `0.0537` n `27`; metal avg `0.575` n `21`; unknown avg `244.9538` n `1066`
- 24h: commodity avg `-0.4288` n `13`; crypto_alt avg `-1.6103` n `240`; crypto_major avg `-1.8851` n `8`; equity avg `-2.9251` n `169`; fx avg `-0.0701` n `6`; index avg `-0.4833` n `27`; metal avg `-0.4501` n `21`; unknown avg `0.0452` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1561`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1558`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1318`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1109`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0929`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0856`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
