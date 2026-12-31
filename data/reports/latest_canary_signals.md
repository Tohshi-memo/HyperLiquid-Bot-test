# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T14:37:46.016860+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.1` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0857` n `13`; crypto_alt avg `-0.2343` n `240`; crypto_major avg `0.0656` n `8`; equity avg `-0.0552` n `209`; fx avg `-0.0143` n `6`; index avg `-0.0104` n `27`; metal avg `0.0479` n `21`; unknown avg `0.7692` n `1505`
- 1h: commodity avg `0.0393` n `13`; crypto_alt avg `-0.4689` n `240`; crypto_major avg `0.0378` n `8`; equity avg `0.1148` n `209`; fx avg `-0.0183` n `6`; index avg `0.0237` n `27`; metal avg `0.371` n `21`; unknown avg `0.4392` n `1479`
- 4h: commodity avg `-0.1854` n `13`; crypto_alt avg `-0.2264` n `240`; crypto_major avg `0.7146` n `8`; equity avg `-0.1518` n `209`; fx avg `-0.0933` n `6`; index avg `-0.0003` n `27`; metal avg `0.6259` n `21`; unknown avg `3.1808` n `1463`
- 24h: commodity avg `0.746` n `13`; crypto_alt avg `1.0621` n `240`; crypto_major avg `3.0514` n `8`; equity avg `-1.1183` n `209`; fx avg `-0.138` n `6`; index avg `-0.1495` n `27`; metal avg `1.4045` n `21`; unknown avg `16.6771` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1617`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1607`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1386`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1339`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1266`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1172`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1065`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1039`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0971`, n `668`, weak_sample_signal
