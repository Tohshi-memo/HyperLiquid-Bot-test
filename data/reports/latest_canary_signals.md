# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T21:22:42.627836+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1233` n `13`; crypto_alt avg `0.0292` n `240`; crypto_major avg `-0.0413` n `8`; equity avg `0.2389` n `169`; fx avg `-0.005` n `6`; index avg `0.015` n `27`; metal avg `-0.0354` n `21`; unknown avg `1.6745` n `1252`
- 1h: commodity avg `0.24` n `13`; crypto_alt avg `1.2059` n `240`; crypto_major avg `1.3521` n `8`; equity avg `2.1628` n `169`; fx avg `0.0279` n `6`; index avg `0.232` n `27`; metal avg `0.6498` n `21`; unknown avg `0.9163` n `1210`
- 4h: commodity avg `0.0948` n `13`; crypto_alt avg `-0.2806` n `240`; crypto_major avg `-0.2718` n `8`; equity avg `1.0029` n `169`; fx avg `0.0132` n `6`; index avg `0.0877` n `27`; metal avg `0.3946` n `21`; unknown avg `4.79` n `1188`
- 24h: commodity avg `-0.1519` n `13`; crypto_alt avg `-0.0719` n `240`; crypto_major avg `3.0414` n `8`; equity avg `2.4738` n `169`; fx avg `0.1142` n `6`; index avg `0.174` n `27`; metal avg `0.6971` n `21`; unknown avg `195.7576` n `1054`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1368`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1008`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
