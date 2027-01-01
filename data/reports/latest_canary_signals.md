# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T04:37:27.298141+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.74` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.004` n `13`; crypto_alt avg `-0.1554` n `240`; crypto_major avg `-0.0889` n `8`; equity avg `0.0198` n `212`; fx avg `-0.0053` n `6`; index avg `0.0012` n `27`; metal avg `0.0002` n `21`; unknown avg `1.5794` n `1505`
- 1h: commodity avg `-0.0128` n `13`; crypto_alt avg `-0.1554` n `240`; crypto_major avg `-0.179` n `8`; equity avg `0.0701` n `212`; fx avg `-0.0148` n `6`; index avg `0.0084` n `27`; metal avg `0.001` n `21`; unknown avg `3.1183` n `1465`
- 4h: commodity avg `0.0087` n `13`; crypto_alt avg `0.2594` n `240`; crypto_major avg `-0.2065` n `8`; equity avg `0.2973` n `212`; fx avg `0.0124` n `6`; index avg `0.0267` n `27`; metal avg `-0.0295` n `21`; unknown avg `1.2355` n `1457`
- 24h: commodity avg `0.3791` n `13`; crypto_alt avg `-2.3846` n `240`; crypto_major avg `-2.3688` n `8`; equity avg `-1.1865` n `212`; fx avg `-0.014` n `6`; index avg `-0.1365` n `27`; metal avg `-0.1926` n `21`; unknown avg `0.3365` n `1069`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1464`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.142`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1411`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1311`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.125`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1203`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
