# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T17:07:37.295114+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.5287` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0508` n `13`; crypto_alt avg `-0.2198` n `240`; crypto_major avg `-0.1086` n `8`; equity avg `0.0811` n `198`; fx avg `0.001` n `6`; index avg `0.0048` n `27`; metal avg `0.0113` n `21`; unknown avg `0.5403` n `1344`
- 1h: commodity avg `0.0662` n `13`; crypto_alt avg `0.0701` n `240`; crypto_major avg `0.4662` n `8`; equity avg `0.126` n `198`; fx avg `-0.0094` n `6`; index avg `0.0038` n `27`; metal avg `-0.0048` n `21`; unknown avg `1.4724` n `1344`
- 4h: commodity avg `-0.08` n `13`; crypto_alt avg `0.9681` n `240`; crypto_major avg `1.5201` n `8`; equity avg `0.8185` n `198`; fx avg `0.0277` n `6`; index avg `0.0702` n `27`; metal avg `-0.0086` n `21`; unknown avg `3.334` n `1330`
- 24h: commodity avg `-0.5035` n `13`; crypto_alt avg `3.6871` n `240`; crypto_major avg `4.5906` n `8`; equity avg `2.4389` n `197`; fx avg `0.0621` n `6`; index avg `0.1803` n `27`; metal avg `0.4952` n `21`; unknown avg `28.281` n `1073`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1336`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1286`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1062`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1033`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.067`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
