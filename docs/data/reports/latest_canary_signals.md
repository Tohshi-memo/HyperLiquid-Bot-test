# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T08:37:44.303601+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0071` n `13`; crypto_alt avg `-0.0681` n `240`; crypto_major avg `0.0047` n `8`; equity avg `-0.0048` n `212`; fx avg `0.002` n `6`; index avg `-0.0032` n `27`; metal avg `0.0014` n `21`; unknown avg `-0.1465` n `1505`
- 1h: commodity avg `0.0042` n `13`; crypto_alt avg `-0.1292` n `240`; crypto_major avg `0.1871` n `8`; equity avg `-0.0197` n `212`; fx avg `0.0054` n `6`; index avg `-0.0087` n `27`; metal avg `0.0054` n `21`; unknown avg `1.643` n `1419`
- 4h: commodity avg `-0.0053` n `13`; crypto_alt avg `0.4228` n `240`; crypto_major avg `0.4072` n `8`; equity avg `0.0366` n `212`; fx avg `-0.0056` n `6`; index avg `0.0116` n `27`; metal avg `0.0109` n `21`; unknown avg `115.6246` n `1391`
- 24h: commodity avg `0.2657` n `13`; crypto_alt avg `-1.6614` n `240`; crypto_major avg `-1.8119` n `8`; equity avg `-0.565` n `212`; fx avg `0.0132` n `6`; index avg `-0.0566` n `27`; metal avg `0.0941` n `21`; unknown avg `6.9393` n `1042`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1472`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1353`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1346`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1319`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.129`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0929`, n `668`, weak_sample_signal
