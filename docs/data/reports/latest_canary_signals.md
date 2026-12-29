# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T16:52:29.854086+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0657` n `13`; crypto_alt avg `0.0441` n `240`; crypto_major avg `0.1462` n `8`; equity avg `0.0083` n `206`; fx avg `-0.0017` n `6`; index avg `0.003` n `27`; metal avg `-0.0062` n `21`; unknown avg `1.1283` n `1412`
- 1h: commodity avg `-0.1449` n `13`; crypto_alt avg `0.1795` n `240`; crypto_major avg `0.1369` n `8`; equity avg `-0.2358` n `206`; fx avg `-0.0718` n `6`; index avg `-0.005` n `27`; metal avg `-0.061` n `21`; unknown avg `9.3672` n `1362`
- 4h: commodity avg `-0.0257` n `13`; crypto_alt avg `-0.3583` n `240`; crypto_major avg `-0.0465` n `8`; equity avg `-0.4269` n `206`; fx avg `-0.0796` n `6`; index avg `-0.0457` n `27`; metal avg `-0.4088` n `21`; unknown avg `1.1284` n `1364`
- 24h: commodity avg `0.0963` n `13`; crypto_alt avg `1.2172` n `240`; crypto_major avg `-0.5775` n `8`; equity avg `0.201` n `206`; fx avg `-0.1338` n `6`; index avg `0.0043` n `27`; metal avg `-0.0247` n `21`; unknown avg `226.5979` n `1132`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1331`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1325`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1295`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.115`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
