# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T03:37:25.824129+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.14` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0365` n `13`; crypto_alt avg `0.0525` n `240`; crypto_major avg `0.1986` n `8`; equity avg `-0.0374` n `212`; fx avg `-0.0025` n `6`; index avg `-0.0021` n `27`; metal avg `0.0029` n `21`; unknown avg `0.4634` n `1505`
- 1h: commodity avg `-0.2321` n `13`; crypto_alt avg `-0.1709` n `240`; crypto_major avg `-0.0426` n `8`; equity avg `-0.0862` n `212`; fx avg `-0.0022` n `6`; index avg `0.0031` n `27`; metal avg `-0.0267` n `21`; unknown avg `1.3561` n `1483`
- 4h: commodity avg `0.1527` n `13`; crypto_alt avg `-1.3356` n `240`; crypto_major avg `-0.3716` n `8`; equity avg `-0.2495` n `212`; fx avg `-0.0199` n `6`; index avg `-0.0239` n `27`; metal avg `-0.1505` n `21`; unknown avg `5.6068` n `1445`
- 24h: commodity avg `1.0155` n `13`; crypto_alt avg `-3.3986` n `240`; crypto_major avg `-2.8653` n `8`; equity avg `-1.1628` n `212`; fx avg `-0.0526` n `6`; index avg `-0.1727` n `27`; metal avg `-0.2007` n `21`; unknown avg `1.9025` n `1121`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1698`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1372`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1366`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1339`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1307`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1283`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.118`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1169`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1126`, n `668`, weak_sample_signal
