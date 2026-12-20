# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T00:37:28.914712+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0005` n `13`; crypto_alt avg `0.2465` n `240`; crypto_major avg `0.1642` n `8`; equity avg `-0.0019` n `170`; fx avg `-0.0007` n `6`; index avg `-0.0054` n `27`; metal avg `-0.0004` n `21`; unknown avg `1.7382` n `1284`
- 1h: commodity avg `-0.0155` n `13`; crypto_alt avg `0.1573` n `240`; crypto_major avg `-0.13` n `8`; equity avg `-0.0099` n `170`; fx avg `0.0005` n `6`; index avg `-0.0051` n `27`; metal avg `0.0021` n `21`; unknown avg `2.1626` n `1250`
- 4h: commodity avg `0.0233` n `13`; crypto_alt avg `0.975` n `240`; crypto_major avg `0.3222` n `8`; equity avg `-0.0005` n `170`; fx avg `0.0065` n `6`; index avg `-0.0051` n `27`; metal avg `0.0002` n `21`; unknown avg `-0.0631` n `1106`
- 24h: commodity avg `-0.0505` n `13`; crypto_alt avg `1.5379` n `240`; crypto_major avg `1.2457` n `8`; equity avg `0.0348` n `170`; fx avg `0.007` n `6`; index avg `0.0043` n `27`; metal avg `0.0342` n `21`; unknown avg `5.3674` n `931`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1153`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0604`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
