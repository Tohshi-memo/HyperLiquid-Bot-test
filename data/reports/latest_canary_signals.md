# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T07:46:14.075119+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0034` n `13`; crypto_alt avg `-0.0001` n `240`; crypto_major avg `-0.083` n `8`; equity avg `0.0162` n `198`; fx avg `0.0026` n `6`; index avg `0.0004` n `27`; metal avg `-0.0012` n `21`; unknown avg `0.1744` n `1370`
- 1h: commodity avg `0.0274` n `13`; crypto_alt avg `0.0773` n `240`; crypto_major avg `-0.3141` n `8`; equity avg `-0.1315` n `198`; fx avg `0.0058` n `6`; index avg `-0.0221` n `27`; metal avg `0.0003` n `21`; unknown avg `19.9245` n `1346`
- 4h: commodity avg `0.0306` n `13`; crypto_alt avg `0.2309` n `240`; crypto_major avg `0.0539` n `8`; equity avg `-0.1154` n `198`; fx avg `0.0075` n `6`; index avg `-0.0301` n `27`; metal avg `0.0148` n `21`; unknown avg `15.5089` n `1312`
- 24h: commodity avg `-0.3485` n `13`; crypto_alt avg `1.7346` n `240`; crypto_major avg `1.7519` n `8`; equity avg `0.2571` n `198`; fx avg `0.0148` n `6`; index avg `-0.0362` n `27`; metal avg `-0.1033` n `21`; unknown avg `177.9675` n `1130`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1282`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.105`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0759`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0651`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0642`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0621`, n `668`, weak_sample_signal
