# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T09:52:27.536310+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0478` n `13`; crypto_alt avg `0.073` n `240`; crypto_major avg `0.1554` n `8`; equity avg `0.0004` n `212`; fx avg `0.0005` n `6`; index avg `0.0018` n `27`; metal avg `0.0026` n `21`; unknown avg `0.5785` n `1505`
- 1h: commodity avg `-0.0317` n `13`; crypto_alt avg `0.1554` n `240`; crypto_major avg `0.4324` n `8`; equity avg `-0.023` n `212`; fx avg `-0.0005` n `6`; index avg `0.0014` n `27`; metal avg `-0.0032` n `21`; unknown avg `0.8663` n `1469`
- 4h: commodity avg `-0.0462` n `13`; crypto_alt avg `0.6242` n `240`; crypto_major avg `0.8296` n `8`; equity avg `-0.0848` n `212`; fx avg `-0.0077` n `6`; index avg `0.0037` n `27`; metal avg `0.0072` n `21`; unknown avg `0.7732` n `1397`
- 24h: commodity avg `0.0542` n `13`; crypto_alt avg `-1.478` n `240`; crypto_major avg `-1.1295` n `8`; equity avg `-0.6619` n `212`; fx avg `-0.1003` n `6`; index avg `-0.0698` n `27`; metal avg `0.0301` n `21`; unknown avg `0.2362` n `1060`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1502`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1336`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1322`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1314`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1299`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1285`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
