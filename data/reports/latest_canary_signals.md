# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T18:37:37.602875+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0052` n `13`; crypto_alt avg `-0.013` n `239`; crypto_major avg `-0.0036` n `8`; equity avg `-0.0021` n `168`; fx avg `-0.0079` n `6`; index avg `0.0029` n `27`; metal avg `-0.029` n `20`; unknown avg `157.8617` n `1267`
- 1h: commodity avg `0.0521` n `13`; crypto_alt avg `0.3868` n `239`; crypto_major avg `0.5155` n `8`; equity avg `-0.0039` n `168`; fx avg `-0.0119` n `6`; index avg `0.0001` n `27`; metal avg `0.0056` n `20`; unknown avg `81.0691` n `1255`
- 4h: commodity avg `0.0519` n `13`; crypto_alt avg `0.9626` n `239`; crypto_major avg `0.9112` n `8`; equity avg `0.401` n `168`; fx avg `-0.0031` n `6`; index avg `0.0371` n `27`; metal avg `0.0191` n `20`; unknown avg `60.7708` n `1211`
- 24h: commodity avg `0.1494` n `13`; crypto_alt avg `1.2334` n `239`; crypto_major avg `2.1524` n `8`; equity avg `1.9871` n `168`; fx avg `0.015` n `6`; index avg `0.2332` n `27`; metal avg `0.0733` n `20`; unknown avg `50.0392` n `1038`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1633`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1513`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1332`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1301`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.064`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
