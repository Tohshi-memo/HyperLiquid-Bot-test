# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T00:37:30.312940+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0249` n `13`; crypto_alt avg `-0.1273` n `239`; crypto_major avg `0.0791` n `8`; equity avg `0.0758` n `168`; fx avg `0.0108` n `6`; index avg `0.0021` n `27`; metal avg `-0.0647` n `21`; unknown avg `0.1971` n `1263`
- 1h: commodity avg `-0.0195` n `13`; crypto_alt avg `0.4438` n `239`; crypto_major avg `0.6374` n `8`; equity avg `0.4141` n `168`; fx avg `0.0378` n `6`; index avg `0.0388` n `27`; metal avg `-0.0961` n `21`; unknown avg `382.728` n `1235`
- 4h: commodity avg `-0.1492` n `13`; crypto_alt avg `-0.6318` n `239`; crypto_major avg `-0.2713` n `8`; equity avg `-0.1213` n `168`; fx avg `0.0406` n `6`; index avg `0.0157` n `27`; metal avg `0.0031` n `21`; unknown avg `413.0513` n `1141`
- 24h: commodity avg `-0.361` n `13`; crypto_alt avg `0.3829` n `239`; crypto_major avg `1.4972` n `8`; equity avg `1.7724` n `168`; fx avg `0.0433` n `6`; index avg `0.2078` n `27`; metal avg `0.0823` n `20`; unknown avg `187.962` n `988`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1514`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1457`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1224`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1216`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.067`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0624`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0581`, n `668`, weak_sample_signal
