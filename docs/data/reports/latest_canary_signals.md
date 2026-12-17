# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T11:07:30.674306+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0677` n `13`; crypto_alt avg `0.1203` n `240`; crypto_major avg `0.384` n `8`; equity avg `-0.0101` n `170`; fx avg `-0.0034` n `6`; index avg `-0.0005` n `27`; metal avg `0.004` n `21`; unknown avg `-0.0423` n `1260`
- 1h: commodity avg `0.1194` n `13`; crypto_alt avg `0.3687` n `240`; crypto_major avg `1.0166` n `8`; equity avg `0.2472` n `170`; fx avg `0.0192` n `6`; index avg `0.0234` n `27`; metal avg `-0.0319` n `21`; unknown avg `0.6135` n `1260`
- 4h: commodity avg `0.0921` n `13`; crypto_alt avg `0.6585` n `240`; crypto_major avg `1.1011` n `8`; equity avg `1.1437` n `170`; fx avg `0.0276` n `6`; index avg `0.1431` n `27`; metal avg `-0.0302` n `21`; unknown avg `0.2418` n `1170`
- 24h: commodity avg `0.9888` n `13`; crypto_alt avg `3.0233` n `240`; crypto_major avg `3.4238` n `8`; equity avg `4.7877` n `170`; fx avg `-0.1258` n `6`; index avg `0.4356` n `27`; metal avg `0.6272` n `21`; unknown avg `2.8606` n `1101`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1806`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0936`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0756`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0579`, n `668`, weak_sample_signal
