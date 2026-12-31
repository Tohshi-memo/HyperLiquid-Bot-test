# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T13:37:39.061329+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0759` n `13`; crypto_alt avg `0.0876` n `240`; crypto_major avg `-0.0508` n `8`; equity avg `0.0951` n `209`; fx avg `0.0071` n `6`; index avg `0.0098` n `27`; metal avg `0.2223` n `21`; unknown avg `0.3203` n `1507`
- 1h: commodity avg `-0.1815` n `13`; crypto_alt avg `-0.0869` n `240`; crypto_major avg `-0.2297` n `8`; equity avg `-0.1986` n `209`; fx avg `-0.0276` n `6`; index avg `-0.0203` n `27`; metal avg `0.2186` n `21`; unknown avg `0.5551` n `1483`
- 4h: commodity avg `-0.092` n `13`; crypto_alt avg `0.2412` n `240`; crypto_major avg `0.6723` n `8`; equity avg `-0.1553` n `209`; fx avg `-0.0697` n `6`; index avg `-0.0092` n `27`; metal avg `0.0935` n `21`; unknown avg `2.5174` n `1463`
- 24h: commodity avg `0.5573` n `13`; crypto_alt avg `1.7226` n `240`; crypto_major avg `3.3085` n `8`; equity avg `-1.7466` n `209`; fx avg `-0.1039` n `6`; index avg `-0.2296` n `27`; metal avg `1.1782` n `21`; unknown avg `17.428` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1639`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1625`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1379`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.134`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1169`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1033`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.099`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
