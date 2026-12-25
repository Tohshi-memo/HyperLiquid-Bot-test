# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T22:22:32.660376+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0025` n `13`; crypto_alt avg `0.0612` n `240`; crypto_major avg `0.0442` n `8`; equity avg `-0.0197` n `198`; fx avg `0.0` n `6`; index avg `0.0021` n `27`; metal avg `-0.0027` n `21`; unknown avg `-0.3367` n `1376`
- 1h: commodity avg `0.0261` n `13`; crypto_alt avg `0.4965` n `240`; crypto_major avg `1.0393` n `8`; equity avg `0.1008` n `198`; fx avg `0.0009` n `6`; index avg `0.0057` n `27`; metal avg `0.0155` n `21`; unknown avg `53.1081` n `1346`
- 4h: commodity avg `0.0948` n `13`; crypto_alt avg `0.7038` n `240`; crypto_major avg `0.9652` n `8`; equity avg `0.0844` n `198`; fx avg `0.0075` n `6`; index avg `0.0128` n `27`; metal avg `0.0186` n `21`; unknown avg `93.8123` n `1186`
- 24h: commodity avg `0.1539` n `13`; crypto_alt avg `0.2523` n `240`; crypto_major avg `1.0533` n `8`; equity avg `-0.2699` n `198`; fx avg `-0.0253` n `6`; index avg `-0.0476` n `27`; metal avg `0.0846` n `21`; unknown avg `102.6334` n `1110`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1132`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
