# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T21:52:37.848100+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0017` n `13`; crypto_alt avg `0.073` n `240`; crypto_major avg `0.051` n `8`; equity avg `-0.1403` n `170`; fx avg `-0.0027` n `6`; index avg `0.0012` n `27`; metal avg `0.0256` n `21`; unknown avg `0.0847` n `1279`
- 1h: commodity avg `-0.0453` n `13`; crypto_alt avg `-0.1415` n `240`; crypto_major avg `-0.4094` n `8`; equity avg `-0.7009` n `170`; fx avg `-0.0185` n `6`; index avg `-0.0598` n `27`; metal avg `-0.0589` n `21`; unknown avg `2.2188` n `1233`
- 4h: commodity avg `0.0555` n `13`; crypto_alt avg `-0.0984` n `240`; crypto_major avg `-0.6828` n `8`; equity avg `-0.5826` n `170`; fx avg `0.0193` n `6`; index avg `-0.0277` n `27`; metal avg `-0.068` n `21`; unknown avg `4.9328` n `1216`
- 24h: commodity avg `0.2694` n `13`; crypto_alt avg `5.9662` n `240`; crypto_major avg `5.4641` n `8`; equity avg `3.9723` n `170`; fx avg `-0.1353` n `6`; index avg `0.4072` n `27`; metal avg `0.6789` n `21`; unknown avg `288.1674` n `1108`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1807`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1787`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1629`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1569`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
