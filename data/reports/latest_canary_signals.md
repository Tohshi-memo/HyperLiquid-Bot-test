# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T07:22:28.938175+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.001` n `13`; crypto_alt avg `0.0373` n `239`; crypto_major avg `0.1351` n `8`; equity avg `0.0321` n `168`; fx avg `-0.0057` n `6`; index avg `0.0016` n `27`; metal avg `0.0063` n `20`; unknown avg `4.8577` n `1264`
- 1h: commodity avg `0.0077` n `13`; crypto_alt avg `-0.2093` n `239`; crypto_major avg `-0.0834` n `8`; equity avg `-0.0175` n `168`; fx avg `0.006` n `6`; index avg `-0.0008` n `27`; metal avg `-0.019` n `20`; unknown avg `45.1906` n `1258`
- 4h: commodity avg `-0.0169` n `13`; crypto_alt avg `-0.5253` n `239`; crypto_major avg `0.1983` n `8`; equity avg `0.2911` n `168`; fx avg `-0.0065` n `6`; index avg `0.0372` n `27`; metal avg `-0.0021` n `20`; unknown avg `6.4753` n `1220`
- 24h: commodity avg `0.0804` n `13`; crypto_alt avg `-2.2573` n `239`; crypto_major avg `-0.3652` n `8`; equity avg `0.625` n `168`; fx avg `0.0058` n `6`; index avg `0.0819` n `27`; metal avg `0.0251` n `20`; unknown avg `336.1543` n `1059`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1647`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1459`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.138`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1336`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0722`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0581`, n `668`, weak_sample_signal
