# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T20:52:26.980057+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.192` n `13`; crypto_alt avg `-0.0572` n `240`; crypto_major avg `-0.0746` n `8`; equity avg `0.001` n `212`; fx avg `0.0073` n `6`; index avg `-0.0083` n `27`; metal avg `-0.007` n `21`; unknown avg `1.7382` n `1505`
- 1h: commodity avg `0.3336` n `13`; crypto_alt avg `-0.364` n `240`; crypto_major avg `-0.4405` n `8`; equity avg `-0.0352` n `212`; fx avg `-0.0015` n `6`; index avg `-0.0131` n `27`; metal avg `-0.0202` n `21`; unknown avg `8.3774` n `1463`
- 4h: commodity avg `0.5842` n `13`; crypto_alt avg `-0.6487` n `240`; crypto_major avg `-0.329` n `8`; equity avg `-0.0048` n `212`; fx avg `-0.0054` n `6`; index avg `-0.005` n `27`; metal avg `-0.0286` n `21`; unknown avg `16.0485` n `1413`
- 24h: commodity avg `0.4748` n `13`; crypto_alt avg `1.729` n `240`; crypto_major avg `0.9088` n `8`; equity avg `0.3051` n `212`; fx avg `0.0313` n `6`; index avg `0.0235` n `27`; metal avg `-0.0219` n `21`; unknown avg `1.2273` n `1052`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.141`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1406`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1384`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1277`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1237`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1222`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
