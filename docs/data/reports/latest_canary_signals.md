# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T23:22:36.243737+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0608` n `13`; crypto_alt avg `-0.0092` n `240`; crypto_major avg `-0.2555` n `8`; equity avg `0.0162` n `169`; fx avg `-0.0106` n `6`; index avg `0.017` n `27`; metal avg `0.0173` n `21`; unknown avg `-0.0855` n `1277`
- 1h: commodity avg `0.0007` n `13`; crypto_alt avg `0.2147` n `240`; crypto_major avg `0.2244` n `8`; equity avg `-0.0017` n `169`; fx avg `0.0001` n `6`; index avg `0.0159` n `27`; metal avg `0.0067` n `21`; unknown avg `27.891` n `1243`
- 4h: commodity avg `0.0029` n `13`; crypto_alt avg `-0.3046` n `240`; crypto_major avg `-0.1488` n `8`; equity avg `-0.1075` n `169`; fx avg `0.0204` n `6`; index avg `0.0139` n `27`; metal avg `-0.0247` n `21`; unknown avg `-0.3983` n `1175`
- 24h: commodity avg `-0.0033` n `13`; crypto_alt avg `0.4587` n `240`; crypto_major avg `1.142` n `8`; equity avg `0.2542` n `169`; fx avg `0.0205` n `6`; index avg `0.0565` n `27`; metal avg `0.0174` n `21`; unknown avg `1.1278` n `1048`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1488`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1447`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1339`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.1002`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
