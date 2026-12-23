# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T19:37:32.732759+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.5339` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0827` n `13`; crypto_alt avg `0.1779` n `240`; crypto_major avg `0.2042` n `8`; equity avg `0.1091` n `196`; fx avg `0.0008` n `6`; index avg `0.0121` n `27`; metal avg `0.0139` n `21`; unknown avg `0.1502` n `1364`
- 1h: commodity avg `0.0167` n `13`; crypto_alt avg `-0.0757` n `240`; crypto_major avg `0.0532` n `8`; equity avg `0.1991` n `196`; fx avg `0.0063` n `6`; index avg `0.0221` n `27`; metal avg `0.0161` n `21`; unknown avg `0.5102` n `1344`
- 4h: commodity avg `0.0679` n `13`; crypto_alt avg `1.1299` n `240`; crypto_major avg `1.8486` n `8`; equity avg `1.3082` n `196`; fx avg `-0.0018` n `6`; index avg `0.105` n `27`; metal avg `0.3147` n `21`; unknown avg `3.8779` n `1328`
- 24h: commodity avg `-0.842` n `13`; crypto_alt avg `2.8931` n `240`; crypto_major avg `3.1994` n `8`; equity avg `1.3014` n `194`; fx avg `-0.0759` n `6`; index avg `0.1419` n `27`; metal avg `0.2651` n `21`; unknown avg `4.6929` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1642`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1093`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0895`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0591`, n `668`, weak_sample_signal
