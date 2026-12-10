# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T23:37:32.609132+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0082` n `13`; crypto_alt avg `0.103` n `240`; crypto_major avg `0.0383` n `8`; equity avg `-0.1367` n `169`; fx avg `0.0` n `6`; index avg `-0.0007` n `27`; metal avg `-0.017` n `21`; unknown avg `-0.2065` n `1272`
- 1h: commodity avg `-0.0131` n `13`; crypto_alt avg `-0.3468` n `240`; crypto_major avg `-0.4339` n `8`; equity avg `-0.2891` n `169`; fx avg `-0.0265` n `6`; index avg `-0.0113` n `27`; metal avg `-0.0354` n `21`; unknown avg `186.1238` n `1222`
- 4h: commodity avg `-0.1622` n `13`; crypto_alt avg `-1.1912` n `240`; crypto_major avg `-1.0663` n `8`; equity avg `-1.2591` n `169`; fx avg `-0.0148` n `6`; index avg `-0.1063` n `27`; metal avg `-0.2593` n `21`; unknown avg `254.7964` n `1130`
- 24h: commodity avg `-0.0057` n `13`; crypto_alt avg `-2.2527` n `240`; crypto_major avg `-4.4194` n `8`; equity avg `-5.4483` n `169`; fx avg `-0.2009` n `6`; index avg `-0.5767` n `27`; metal avg `-1.4621` n `21`; unknown avg `582.5946` n `1010`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1759`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1493`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1364`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.099`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
