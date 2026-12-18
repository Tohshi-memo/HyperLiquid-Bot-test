# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T15:52:41.649897+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0664` n `13`; crypto_alt avg `0.2371` n `240`; crypto_major avg `0.1252` n `8`; equity avg `0.4303` n `170`; fx avg `-0.0031` n `6`; index avg `0.0596` n `27`; metal avg `0.0072` n `21`; unknown avg `-0.2501` n `1279`
- 1h: commodity avg `0.0902` n `13`; crypto_alt avg `-0.1812` n `240`; crypto_major avg `0.3602` n `8`; equity avg `0.0408` n `170`; fx avg `-0.0252` n `6`; index avg `0.0451` n `27`; metal avg `0.0608` n `21`; unknown avg `28.7808` n `1259`
- 4h: commodity avg `0.2489` n `13`; crypto_alt avg `0.7867` n `240`; crypto_major avg `1.1664` n `8`; equity avg `1.2507` n `170`; fx avg `-0.0957` n `6`; index avg `0.1116` n `27`; metal avg `0.037` n `21`; unknown avg `29.075` n `1249`
- 24h: commodity avg `0.2014` n `13`; crypto_alt avg `0.3428` n `240`; crypto_major avg `-0.5587` n `8`; equity avg `0.8584` n `170`; fx avg `0.003` n `6`; index avg `0.1374` n `27`; metal avg `-0.2909` n `21`; unknown avg `280.256` n `1110`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1376`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1246`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0886`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
