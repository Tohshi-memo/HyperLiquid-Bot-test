# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T02:07:44.636340+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0013` n `13`; crypto_alt avg `0.2708` n `240`; crypto_major avg `0.1779` n `8`; equity avg `0.0075` n `212`; fx avg `0.0113` n `6`; index avg `0.005` n `27`; metal avg `0.0017` n `21`; unknown avg `0.3183` n `1479`
- 1h: commodity avg `0.0095` n `13`; crypto_alt avg `-0.0253` n `240`; crypto_major avg `0.0307` n `8`; equity avg `0.0783` n `212`; fx avg `0.0143` n `6`; index avg `0.0046` n `27`; metal avg `-0.0505` n `21`; unknown avg `0.5667` n `1481`
- 4h: commodity avg `0.004` n `13`; crypto_alt avg `0.051` n `240`; crypto_major avg `-0.3726` n `8`; equity avg `0.0437` n `212`; fx avg `0.0324` n `6`; index avg `0.0094` n `27`; metal avg `-0.1001` n `21`; unknown avg `0.9067` n `1384`
- 24h: commodity avg `0.5539` n `13`; crypto_alt avg `-1.7946` n `240`; crypto_major avg `-1.7313` n `8`; equity avg `-1.1246` n `212`; fx avg `-0.0258` n `6`; index avg `-0.1223` n `27`; metal avg `1.033` n `21`; unknown avg `0.137` n `1069`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1404`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1347`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1271`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1264`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1147`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1143`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1135`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
