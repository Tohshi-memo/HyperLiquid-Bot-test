# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T14:22:32.955008+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0009` n `13`; crypto_alt avg `-0.175` n `240`; crypto_major avg `-0.0399` n `8`; equity avg `0.0182` n `212`; fx avg `-0.0006` n `6`; index avg `0.0009` n `27`; metal avg `0.0005` n `21`; unknown avg `2.164` n `1505`
- 1h: commodity avg `-0.0069` n `13`; crypto_alt avg `-0.0905` n `240`; crypto_major avg `-0.0223` n `8`; equity avg `-0.0627` n `212`; fx avg `0.0084` n `6`; index avg `-0.0066` n `27`; metal avg `-0.0219` n `21`; unknown avg `0.7908` n `1481`
- 4h: commodity avg `-0.0759` n `13`; crypto_alt avg `0.6603` n `240`; crypto_major avg `0.2835` n `8`; equity avg `-0.0208` n `212`; fx avg `0.0069` n `6`; index avg `0.0071` n `27`; metal avg `-0.022` n `21`; unknown avg `0.3275` n `1461`
- 24h: commodity avg `0.1208` n `13`; crypto_alt avg `-0.4324` n `240`; crypto_major avg `-1.2219` n `8`; equity avg `-0.5377` n `212`; fx avg `-0.005` n `6`; index avg `-0.0745` n `27`; metal avg `-0.3664` n `21`; unknown avg `-0.1554` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1494`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1455`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1354`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1326`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.125`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1234`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1157`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0985`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal
