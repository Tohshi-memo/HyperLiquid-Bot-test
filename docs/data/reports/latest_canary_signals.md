# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T17:37:27.681607+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.31` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-1.6124` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0265` n `13`; crypto_alt avg `-0.3418` n `240`; crypto_major avg `-0.2523` n `8`; equity avg `-0.2798` n `169`; fx avg `0.0063` n `6`; index avg `-0.0147` n `27`; metal avg `-0.0164` n `21`; unknown avg `3.9754` n `1268`
- 1h: commodity avg `-0.018` n `13`; crypto_alt avg `-0.8843` n `240`; crypto_major avg `-0.7001` n `8`; equity avg `-0.6242` n `169`; fx avg `0.0058` n `6`; index avg `-0.0388` n `27`; metal avg `-0.0147` n `21`; unknown avg `3.3236` n `1260`
- 4h: commodity avg `-0.011` n `13`; crypto_alt avg `-0.5942` n `240`; crypto_major avg `-0.33` n `8`; equity avg `1.2824` n `169`; fx avg `-0.0221` n `6`; index avg `0.0832` n `27`; metal avg `-0.0035` n `21`; unknown avg `65.8626` n `1246`
- 24h: commodity avg `-0.2227` n `13`; crypto_alt avg `0.1109` n `240`; crypto_major avg `3.9116` n `8`; equity avg `1.5477` n `169`; fx avg `0.1108` n `6`; index avg `0.1252` n `27`; metal avg `0.2499` n `21`; unknown avg `16.6736` n `1079`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1231`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1205`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1028`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0762`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0609`, n `668`, weak_sample_signal
