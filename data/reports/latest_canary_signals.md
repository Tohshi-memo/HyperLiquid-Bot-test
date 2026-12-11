# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T02:52:38.177170+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0074` n `13`; crypto_alt avg `-0.2131` n `240`; crypto_major avg `-0.2294` n `8`; equity avg `-0.0888` n `169`; fx avg `0.0006` n `6`; index avg `-0.0109` n `27`; metal avg `-0.0013` n `21`; unknown avg `2.4141` n `1270`
- 1h: commodity avg `-0.1996` n `13`; crypto_alt avg `-0.4521` n `240`; crypto_major avg `-0.5043` n `8`; equity avg `0.0118` n `169`; fx avg `-0.0022` n `6`; index avg `-0.0122` n `27`; metal avg `-0.1358` n `21`; unknown avg `2.0545` n `1260`
- 4h: commodity avg `-0.2849` n `13`; crypto_alt avg `-0.3132` n `240`; crypto_major avg `-0.4298` n `8`; equity avg `-1.1006` n `169`; fx avg `0.0622` n `6`; index avg `-0.1604` n `27`; metal avg `-0.3931` n `21`; unknown avg `0.0573` n `1208`
- 24h: commodity avg `-0.081` n `13`; crypto_alt avg `-2.1553` n `240`; crypto_major avg `-3.206` n `8`; equity avg `-4.5707` n `169`; fx avg `-0.0856` n `6`; index avg `-0.5684` n `27`; metal avg `-1.2504` n `21`; unknown avg `577.5015` n `1010`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.192`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.165`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1458`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1219`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
