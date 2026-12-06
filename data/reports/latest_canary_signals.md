# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T20:52:26.070910+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0169` n `13`; crypto_alt avg `0.0097` n `240`; crypto_major avg `-0.0913` n `8`; equity avg `-0.0127` n `169`; fx avg `-0.0121` n `6`; index avg `-0.0087` n `27`; metal avg `-0.0067` n `21`; unknown avg `157.481` n `1271`
- 1h: commodity avg `-0.0003` n `13`; crypto_alt avg `0.2582` n `240`; crypto_major avg `0.0479` n `8`; equity avg `-0.2777` n `169`; fx avg `-0.0121` n `6`; index avg `-0.0326` n `27`; metal avg `-0.0219` n `21`; unknown avg `43.1265` n `1241`
- 4h: commodity avg `-0.0182` n `13`; crypto_alt avg `-0.1246` n `240`; crypto_major avg `0.2121` n `8`; equity avg `0.1343` n `169`; fx avg `0.0149` n `6`; index avg `-0.0083` n `27`; metal avg `0.0216` n `21`; unknown avg `-0.4059` n `1193`
- 24h: commodity avg `0.111` n `13`; crypto_alt avg `6.1103` n `240`; crypto_major avg `7.771` n `8`; equity avg `2.0313` n `169`; fx avg `0.0576` n `6`; index avg `0.1451` n `27`; metal avg `0.1708` n `21`; unknown avg `77.0923` n `1067`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1404`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1396`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1242`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1008`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.076`, n `668`, weak_sample_signal
