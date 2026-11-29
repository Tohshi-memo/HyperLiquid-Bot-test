# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T20:37:29.824189+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.009` n `13`; crypto_alt avg `0.0426` n `239`; crypto_major avg `0.0199` n `8`; equity avg `-0.0377` n `168`; fx avg `0.0005` n `6`; index avg `-0.0068` n `27`; metal avg `-0.0075` n `21`; unknown avg `3.4037` n `1267`
- 1h: commodity avg `-0.0268` n `13`; crypto_alt avg `-0.2267` n `239`; crypto_major avg `-0.3099` n `8`; equity avg `0.0146` n `168`; fx avg `-0.0009` n `6`; index avg `-0.0045` n `27`; metal avg `0.0087` n `21`; unknown avg `189.1491` n `1257`
- 4h: commodity avg `0.0546` n `13`; crypto_alt avg `0.0746` n `239`; crypto_major avg `-0.059` n `8`; equity avg `0.3498` n `168`; fx avg `-0.0179` n `6`; index avg `-0.0003` n `27`; metal avg `0.0483` n `20`; unknown avg `3.6116` n `1209`
- 24h: commodity avg `0.0069` n `13`; crypto_alt avg `0.9671` n `239`; crypto_major avg `1.7231` n `8`; equity avg `2.0082` n `168`; fx avg `0.0114` n `6`; index avg `0.2081` n `27`; metal avg `0.0917` n `20`; unknown avg `168.0328` n `1036`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1615`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1498`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1323`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1312`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0619`, n `668`, weak_sample_signal
