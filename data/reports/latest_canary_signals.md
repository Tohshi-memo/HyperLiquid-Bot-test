# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T00:37:30.718756+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.014` n `13`; crypto_alt avg `0.0104` n `240`; crypto_major avg `-0.2612` n `8`; equity avg `0.0671` n `169`; fx avg `-0.0121` n `6`; index avg `0.0112` n `27`; metal avg `-0.0489` n `21`; unknown avg `0.0545` n `1275`
- 1h: commodity avg `0.0614` n `13`; crypto_alt avg `0.2736` n `240`; crypto_major avg `0.1085` n `8`; equity avg `-0.1323` n `169`; fx avg `-0.0372` n `6`; index avg `-0.0229` n `27`; metal avg `-0.0125` n `21`; unknown avg `0.1314` n `1243`
- 4h: commodity avg `0.0465` n `13`; crypto_alt avg `-0.3423` n `240`; crypto_major avg `-0.2525` n `8`; equity avg `-0.1593` n `169`; fx avg `-0.0223` n `6`; index avg `0.0038` n `27`; metal avg `0.03` n `21`; unknown avg `-0.3594` n `1185`
- 24h: commodity avg `0.0993` n `13`; crypto_alt avg `-0.1581` n `240`; crypto_major avg `0.7105` n `8`; equity avg `0.1114` n `169`; fx avg `-0.0163` n `6`; index avg `0.0502` n `27`; metal avg `0.0747` n `21`; unknown avg `-0.3101` n `1044`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1472`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.143`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1321`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1049`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
