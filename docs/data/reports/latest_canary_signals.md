# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T06:52:27.808111+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.43` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0049` n `13`; crypto_alt avg `0.1545` n `240`; crypto_major avg `-0.0028` n `8`; equity avg `0.0249` n `212`; fx avg `0.0007` n `6`; index avg `0.0027` n `27`; metal avg `0.0092` n `21`; unknown avg `0.1904` n `1503`
- 1h: commodity avg `-0.0004` n `13`; crypto_alt avg `0.7114` n `240`; crypto_major avg `0.4743` n `8`; equity avg `-0.0178` n `212`; fx avg `-0.0077` n `6`; index avg `0.0046` n `27`; metal avg `0.0163` n `21`; unknown avg `0.2454` n `1459`
- 4h: commodity avg `-0.0007` n `13`; crypto_alt avg `0.5195` n `240`; crypto_major avg `0.3069` n `8`; equity avg `0.1539` n `212`; fx avg `-0.0125` n `6`; index avg `0.0261` n `27`; metal avg `0.0134` n `21`; unknown avg `4.6513` n `1435`
- 24h: commodity avg `0.3937` n `13`; crypto_alt avg `-1.478` n `240`; crypto_major avg `-1.9144` n `8`; equity avg `-0.7278` n `212`; fx avg `0.0219` n `6`; index avg `-0.0862` n `27`; metal avg `-0.0145` n `21`; unknown avg `0.1452` n `1061`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1425`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1398`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1366`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1257`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1239`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1204`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
