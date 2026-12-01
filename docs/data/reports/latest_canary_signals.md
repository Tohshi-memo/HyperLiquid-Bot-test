# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T10:22:27.436314+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0854` n `13`; crypto_alt avg `0.0264` n `239`; crypto_major avg `0.1054` n `8`; equity avg `-0.059` n `168`; fx avg `-0.0021` n `6`; index avg `-0.0153` n `27`; metal avg `0.0139` n `21`; unknown avg `0.017` n `1265`
- 1h: commodity avg `0.1469` n `13`; crypto_alt avg `0.2301` n `239`; crypto_major avg `0.3212` n `8`; equity avg `0.469` n `168`; fx avg `0.0276` n `6`; index avg `0.0296` n `27`; metal avg `0.0227` n `21`; unknown avg `158.8596` n `1259`
- 4h: commodity avg `-0.0366` n `13`; crypto_alt avg `0.3641` n `239`; crypto_major avg `0.6824` n `8`; equity avg `0.9637` n `168`; fx avg `0.105` n `6`; index avg `0.0605` n `27`; metal avg `0.2834` n `21`; unknown avg `2.8223` n `1239`
- 24h: commodity avg `-0.1565` n `13`; crypto_alt avg `2.5028` n `239`; crypto_major avg `2.3893` n `8`; equity avg `2.3078` n `168`; fx avg `0.0205` n `6`; index avg `0.1659` n `27`; metal avg `0.0183` n `21`; unknown avg `108.306` n `1071`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0989`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0617`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0517`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0499`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0457`, n `668`, weak_sample_signal
