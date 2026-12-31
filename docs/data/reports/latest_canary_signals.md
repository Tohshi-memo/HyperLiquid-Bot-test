# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T20:07:44.379148+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.19` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0336` n `13`; crypto_alt avg `-0.0398` n `240`; crypto_major avg `-0.134` n `8`; equity avg `0.2027` n `212`; fx avg `-0.0014` n `6`; index avg `0.0134` n `27`; metal avg `0.0085` n `21`; unknown avg `139.5332` n `1458`
- 1h: commodity avg `0.0222` n `13`; crypto_alt avg `0.0897` n `240`; crypto_major avg `0.2309` n `8`; equity avg `0.2728` n `212`; fx avg `-0.0013` n `6`; index avg `0.0095` n `27`; metal avg `-0.026` n `21`; unknown avg `5.1515` n `1458`
- 4h: commodity avg `-0.0324` n `13`; crypto_alt avg `-0.1464` n `240`; crypto_major avg `-0.1893` n `8`; equity avg `0.041` n `212`; fx avg `-0.0398` n `6`; index avg `-0.0399` n `27`; metal avg `-0.0345` n `21`; unknown avg `2.1838` n `1460`
- 24h: commodity avg `1.1989` n `13`; crypto_alt avg `0.6028` n `240`; crypto_major avg `1.8237` n `8`; equity avg `-0.6371` n `212`; fx avg `-0.1337` n `6`; index avg `-0.1062` n `27`; metal avg `1.4152` n `21`; unknown avg `3.7949` n `1077`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1515`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1449`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.14`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1381`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1231`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1126`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1102`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1094`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
