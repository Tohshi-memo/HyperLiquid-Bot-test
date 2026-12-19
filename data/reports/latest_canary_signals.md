# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T14:37:29.393521+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0` n `13`; crypto_alt avg `0.0528` n `240`; crypto_major avg `0.0032` n `8`; equity avg `-0.0307` n `170`; fx avg `0.0021` n `6`; index avg `-0.0018` n `27`; metal avg `-0.0009` n `21`; unknown avg `0.0471` n `1288`
- 1h: commodity avg `0.0007` n `13`; crypto_alt avg `0.1355` n `240`; crypto_major avg `0.2306` n `8`; equity avg `0.0031` n `170`; fx avg `0.0019` n `6`; index avg `-0.0075` n `27`; metal avg `0.0035` n `21`; unknown avg `0.1002` n `1270`
- 4h: commodity avg `0.0219` n `13`; crypto_alt avg `-0.1938` n `240`; crypto_major avg `0.0415` n `8`; equity avg `0.0182` n `170`; fx avg `0.0058` n `6`; index avg `-0.0018` n `27`; metal avg `-0.0074` n `21`; unknown avg `0.5635` n `1252`
- 24h: commodity avg `-0.1336` n `13`; crypto_alt avg `4.387` n `240`; crypto_major avg `6.0456` n `8`; equity avg `2.0814` n `170`; fx avg `-0.0127` n `6`; index avg `0.1934` n `27`; metal avg `0.2799` n `21`; unknown avg `4.9107` n `953`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0762`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0649`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0648`, n `668`, weak_sample_signal
