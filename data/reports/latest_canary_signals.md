# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T13:22:28.110158+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0268` n `13`; crypto_alt avg `0.1278` n `240`; crypto_major avg `-0.0954` n `8`; equity avg `-0.168` n `170`; fx avg `0.0023` n `6`; index avg `-0.0197` n `27`; metal avg `-0.0235` n `21`; unknown avg `0.269` n `1278`
- 1h: commodity avg `0.0741` n `13`; crypto_alt avg `0.0486` n `240`; crypto_major avg `-0.2091` n `8`; equity avg `-0.1931` n `170`; fx avg `-0.0235` n `6`; index avg `-0.0286` n `27`; metal avg `0.1554` n `21`; unknown avg `-0.0272` n `1262`
- 4h: commodity avg `0.0768` n `13`; crypto_alt avg `0.7616` n `240`; crypto_major avg `1.3055` n `8`; equity avg `0.4746` n `170`; fx avg `-0.0907` n `6`; index avg `0.0321` n `27`; metal avg `0.2355` n `21`; unknown avg `0.2952` n `1248`
- 24h: commodity avg `0.5342` n `13`; crypto_alt avg `3.4001` n `240`; crypto_major avg `3.5232` n `8`; equity avg `3.9417` n `170`; fx avg `-0.1423` n `6`; index avg `0.3582` n `27`; metal avg `0.9229` n `21`; unknown avg `2.2985` n `1100`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1758`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1486`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1313`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0717`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0679`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0675`, n `668`, weak_sample_signal
