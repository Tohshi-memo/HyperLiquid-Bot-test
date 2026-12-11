# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T01:07:25.298796+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0011` n `13`; crypto_alt avg `0.0717` n `240`; crypto_major avg `-0.0159` n `8`; equity avg `-0.1891` n `169`; fx avg `0.0127` n `6`; index avg `-0.0511` n `27`; metal avg `-0.064` n `21`; unknown avg `-0.3059` n `1256`
- 1h: commodity avg `-0.0569` n `13`; crypto_alt avg `0.5034` n `240`; crypto_major avg `0.8364` n `8`; equity avg `0.265` n `169`; fx avg `0.012` n `6`; index avg `0.0389` n `27`; metal avg `0.0683` n `21`; unknown avg `2.3023` n `1254`
- 4h: commodity avg `-0.2567` n `13`; crypto_alt avg `-0.3052` n `240`; crypto_major avg `-0.3221` n `8`; equity avg `-1.0384` n `169`; fx avg `0.001` n `6`; index avg `-0.0989` n `27`; metal avg `-0.2313` n `21`; unknown avg `241.6654` n `1188`
- 24h: commodity avg `-0.0684` n `13`; crypto_alt avg `-1.5451` n `240`; crypto_major avg `-3.021` n `8`; equity avg `-4.8781` n `169`; fx avg `-0.1043` n `6`; index avg `-0.5245` n `27`; metal avg `-1.2372` n `21`; unknown avg `576.1431` n `1014`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1828`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1557`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1416`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0722`, n `668`, weak_sample_signal
