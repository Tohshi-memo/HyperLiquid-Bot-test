# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T16:07:43.024816+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0061` n `13`; crypto_alt avg `0.0251` n `240`; crypto_major avg `0.1651` n `8`; equity avg `0.0125` n `212`; fx avg `0.0021` n `6`; index avg `-0.0001` n `27`; metal avg `0.022` n `21`; unknown avg `0.4778` n `1461`
- 1h: commodity avg `-0.0188` n `13`; crypto_alt avg `0.254` n `240`; crypto_major avg `0.2788` n `8`; equity avg `0.0519` n `212`; fx avg `0.0051` n `6`; index avg `-0.0058` n `27`; metal avg `0.0301` n `21`; unknown avg `4.2118` n `1461`
- 4h: commodity avg `-0.0569` n `13`; crypto_alt avg `-0.0003` n `240`; crypto_major avg `-0.0767` n `8`; equity avg `-0.0401` n `212`; fx avg `0.0172` n `6`; index avg `-0.0365` n `27`; metal avg `0.0016` n `21`; unknown avg `3.6287` n `1463`
- 24h: commodity avg `-0.171` n `13`; crypto_alt avg `1.8091` n `240`; crypto_major avg `0.8739` n `8`; equity avg `0.3465` n `212`; fx avg `-0.0036` n `6`; index avg `-0.0132` n `27`; metal avg `-0.0955` n `21`; unknown avg `0.0546` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1475`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1462`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1372`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1366`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1303`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1237`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1229`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1143`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
