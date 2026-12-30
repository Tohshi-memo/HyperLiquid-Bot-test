# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T06:52:32.639522+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0848` n `13`; crypto_alt avg `-0.0006` n `240`; crypto_major avg `-0.0531` n `8`; equity avg `0.0086` n `206`; fx avg `-0.0048` n `6`; index avg `-0.0075` n `27`; metal avg `-0.0079` n `21`; unknown avg `1.2467` n `1506`
- 1h: commodity avg `-0.1383` n `13`; crypto_alt avg `-0.0764` n `240`; crypto_major avg `-0.1623` n `8`; equity avg `-0.0164` n `206`; fx avg `-0.0238` n `6`; index avg `-0.0057` n `27`; metal avg `0.0223` n `21`; unknown avg `110.9262` n `1458`
- 4h: commodity avg `-0.3138` n `13`; crypto_alt avg `1.1427` n `240`; crypto_major avg `0.7752` n `8`; equity avg `0.3257` n `206`; fx avg `-0.0848` n `6`; index avg `0.0361` n `27`; metal avg `0.146` n `21`; unknown avg `1.7277` n `1428`
- 24h: commodity avg `-0.7723` n `13`; crypto_alt avg `0.5174` n `240`; crypto_major avg `-1.3289` n `8`; equity avg `-1.1681` n `206`; fx avg `-0.1418` n `6`; index avg `-0.0797` n `27`; metal avg `-0.4321` n `21`; unknown avg `1.3972` n `1080`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1631`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1509`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1425`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1348`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0992`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
