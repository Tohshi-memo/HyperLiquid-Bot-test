# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T10:37:25.862272+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.7969` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7351` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0038` n `13`; crypto_alt avg `0.0457` n `239`; crypto_major avg `0.1064` n `8`; equity avg `0.0316` n `168`; fx avg `0.0006` n `6`; index avg `0.0038` n `27`; metal avg `0.0058` n `20`; unknown avg `163.0961` n `1266`
- 1h: commodity avg `-0.0124` n `13`; crypto_alt avg `-0.5647` n `239`; crypto_major avg `-0.4073` n `8`; equity avg `-0.2086` n `168`; fx avg `-0.0055` n `6`; index avg `-0.0156` n `27`; metal avg `-0.0392` n `20`; unknown avg `116.8235` n `1172`
- 4h: commodity avg `-0.0518` n `13`; crypto_alt avg `-1.5104` n `239`; crypto_major avg `-1.8684` n `8`; equity avg `-0.7469` n `168`; fx avg `0.0031` n `6`; index avg `-0.0715` n `27`; metal avg `-0.1333` n `20`; unknown avg `120.2305` n `1154`
- 24h: commodity avg `0.0483` n `13`; crypto_alt avg `-3.1326` n `239`; crypto_major avg `-1.6301` n `8`; equity avg `-0.043` n `168`; fx avg `0.0043` n `6`; index avg `0.0174` n `27`; metal avg `-0.0951` n `20`; unknown avg `51.5287` n `1073`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.144`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1151`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.062`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0587`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0578`, n `668`, weak_sample_signal
