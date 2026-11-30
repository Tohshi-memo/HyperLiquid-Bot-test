# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T12:22:27.518421+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0619` n `13`; crypto_alt avg `0.0905` n `239`; crypto_major avg `0.0674` n `8`; equity avg `0.2094` n `168`; fx avg `-0.0014` n `6`; index avg `0.0374` n `27`; metal avg `0.0434` n `21`; unknown avg `135.6116` n `1267`
- 1h: commodity avg `-0.0769` n `13`; crypto_alt avg `-0.359` n `239`; crypto_major avg `-0.8161` n `8`; equity avg `-0.5203` n `168`; fx avg `0.0005` n `6`; index avg `-0.0277` n `27`; metal avg `-0.0945` n `21`; unknown avg `40.3461` n `1251`
- 4h: commodity avg `-0.1481` n `13`; crypto_alt avg `-0.0312` n `239`; crypto_major avg `-0.6656` n `8`; equity avg `-0.3301` n `168`; fx avg `-0.013` n `6`; index avg `-0.0307` n `27`; metal avg `-0.1081` n `21`; unknown avg `127.2154` n `1205`
- 24h: commodity avg `-0.0193` n `13`; crypto_alt avg `1.5664` n `239`; crypto_major avg `1.4694` n `8`; equity avg `1.7361` n `168`; fx avg `-0.136` n `6`; index avg `0.2748` n `27`; metal avg `-0.0836` n `20`; unknown avg `7.3082` n `1020`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1447`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1385`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0666`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0635`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0619`, n `668`, weak_sample_signal
