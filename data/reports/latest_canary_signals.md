# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T19:37:30.934708+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0023` n `13`; crypto_alt avg `-0.0087` n `240`; crypto_major avg `0.0589` n `8`; equity avg `-0.0041` n `170`; fx avg `-0.0008` n `6`; index avg `0.0007` n `27`; metal avg `-0.0058` n `21`; unknown avg `2.0669` n `1288`
- 1h: commodity avg `-0.003` n `13`; crypto_alt avg `0.1741` n `240`; crypto_major avg `0.6325` n `8`; equity avg `0.0587` n `170`; fx avg `-0.0066` n `6`; index avg `0.0022` n `27`; metal avg `0.0042` n `21`; unknown avg `6.4053` n `1270`
- 4h: commodity avg `-0.0007` n `13`; crypto_alt avg `-0.5585` n `240`; crypto_major avg `-0.5354` n `8`; equity avg `-0.1704` n `170`; fx avg `0.0086` n `6`; index avg `-0.0158` n `27`; metal avg `-0.0162` n `21`; unknown avg `0.4222` n `1218`
- 24h: commodity avg `-0.0342` n `13`; crypto_alt avg `1.6111` n `240`; crypto_major avg `2.6697` n `8`; equity avg `0.9701` n `170`; fx avg `0.0337` n `6`; index avg `0.0111` n `27`; metal avg `0.0616` n `21`; unknown avg `28.4843` n `915`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1161`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.071`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0623`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
