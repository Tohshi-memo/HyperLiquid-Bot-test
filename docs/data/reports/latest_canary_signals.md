# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T20:52:26.430081+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.004` n `13`; crypto_alt avg `0.0027` n `239`; crypto_major avg `0.0249` n `8`; equity avg `0.0011` n `168`; fx avg `0.0002` n `6`; index avg `0.0033` n `27`; metal avg `-0.0001` n `21`; unknown avg `1.1582` n `1265`
- 1h: commodity avg `-0.0267` n `13`; crypto_alt avg `-0.3009` n `239`; crypto_major avg `-0.3829` n `8`; equity avg `-0.0694` n `168`; fx avg `-0.0` n `6`; index avg `-0.0083` n `27`; metal avg `-0.0159` n `21`; unknown avg `3.7222` n `1251`
- 4h: commodity avg `0.0521` n `13`; crypto_alt avg `-0.0115` n `239`; crypto_major avg `-0.1142` n `8`; equity avg `0.294` n `168`; fx avg `-0.0216` n `6`; index avg `-0.001` n `27`; metal avg `0.0454` n `20`; unknown avg `1.9958` n `1209`
- 24h: commodity avg `0.0107` n `13`; crypto_alt avg `1.0001` n `239`; crypto_major avg `1.7117` n `8`; equity avg `1.9969` n `168`; fx avg `0.0127` n `6`; index avg `0.2143` n `27`; metal avg `0.0911` n `20`; unknown avg `119.8481` n `1034`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1608`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1489`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1312`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.129`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.064`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0615`, n `668`, weak_sample_signal
