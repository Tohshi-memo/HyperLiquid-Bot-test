# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T17:07:49.336885+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0686` n `13`; crypto_alt avg `0.0493` n `240`; crypto_major avg `-0.0631` n `8`; equity avg `-0.1319` n `206`; fx avg `-0.014` n `6`; index avg `-0.0185` n `27`; metal avg `-0.0064` n `21`; unknown avg `0.0377` n `1380`
- 1h: commodity avg `-0.0521` n `13`; crypto_alt avg `0.272` n `240`; crypto_major avg `0.1892` n `8`; equity avg `-0.269` n `206`; fx avg `-0.059` n `6`; index avg `-0.0186` n `27`; metal avg `-0.0674` n `21`; unknown avg `5.3702` n `1384`
- 4h: commodity avg `-0.0323` n `13`; crypto_alt avg `-0.4125` n `240`; crypto_major avg `-0.1426` n `8`; equity avg `-0.7119` n `206`; fx avg `-0.0907` n `6`; index avg `-0.0723` n `27`; metal avg `-0.3292` n `21`; unknown avg `1.3227` n `1366`
- 24h: commodity avg `-0.0058` n `13`; crypto_alt avg `1.3844` n `240`; crypto_major avg `-0.5363` n `8`; equity avg `0.1306` n `206`; fx avg `-0.1506` n `6`; index avg `-0.0091` n `27`; metal avg `-0.0373` n `21`; unknown avg `0.9595` n `1132`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1344`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1311`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1297`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1135`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal
