# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T11:52:28.357374+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `2.0223` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `1.6501` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0195` n `13`; crypto_alt avg `-0.0922` n `240`; crypto_major avg `-0.1345` n `8`; equity avg `-0.1141` n `169`; fx avg `0.0182` n `6`; index avg `-0.0271` n `27`; metal avg `0.0058` n `21`; unknown avg `-0.053` n `1276`
- 1h: commodity avg `0.0817` n `13`; crypto_alt avg `0.2719` n `240`; crypto_major avg `0.3228` n `8`; equity avg `0.0193` n `169`; fx avg `-0.0057` n `6`; index avg `-0.0005` n `27`; metal avg `-0.0565` n `21`; unknown avg `0.2289` n `1264`
- 4h: commodity avg `-0.2309` n `13`; crypto_alt avg `1.1005` n `240`; crypto_major avg `1.498` n `8`; equity avg `-0.5243` n `169`; fx avg `0.0288` n `6`; index avg `-0.0978` n `27`; metal avg `-0.1521` n `21`; unknown avg `0.6945` n `1188`
- 24h: commodity avg `-0.5143` n `13`; crypto_alt avg `-3.3261` n `240`; crypto_major avg `-3.1018` n `8`; equity avg `-1.7168` n `169`; fx avg `0.1027` n `6`; index avg `-0.2353` n `27`; metal avg `-0.0858` n `21`; unknown avg `0.2088` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1584`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1397`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1195`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1131`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1097`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0999`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
