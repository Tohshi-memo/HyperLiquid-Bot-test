# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T16:52:30.485701+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0055` n `13`; crypto_alt avg `0.0313` n `240`; crypto_major avg `0.0253` n `8`; equity avg `-0.0165` n `212`; fx avg `0.0014` n `6`; index avg `0.0005` n `27`; metal avg `0.0066` n `21`; unknown avg `0.1428` n `1505`
- 1h: commodity avg `0.0022` n `13`; crypto_alt avg `0.3231` n `240`; crypto_major avg `0.192` n `8`; equity avg `-0.0868` n `212`; fx avg `0.0078` n `6`; index avg `0.0021` n `27`; metal avg `0.0235` n `21`; unknown avg `4.0771` n `1465`
- 4h: commodity avg `-0.0364` n `13`; crypto_alt avg `0.2628` n `240`; crypto_major avg `0.1518` n `8`; equity avg `-0.1174` n `212`; fx avg `0.0167` n `6`; index avg `-0.0338` n `27`; metal avg `0.0192` n `21`; unknown avg `6.2857` n `1465`
- 24h: commodity avg `0.012` n `13`; crypto_alt avg `2.3491` n `240`; crypto_major avg `1.4498` n `8`; equity avg `0.4272` n `212`; fx avg `0.0363` n `6`; index avg `0.0139` n `27`; metal avg `-0.0551` n `21`; unknown avg `0.0225` n `1060`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1487`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1437`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1392`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1382`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1264`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1258`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1224`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
